# Phản tư và khai báo sử dụng AI · Lab Day 28 (Buổi 13)

## 1. Khai báo sử dụng công cụ AI

- Công cụ đã dùng (ghi `Không sử dụng` nếu tự làm hoàn toàn): Trợ lý lập trình AI (Antigravity / Gemini) hỗ trợ giải thích cấu trúc lab, rà soát các ca biên, viết mã cho 5 module trong `starter/` và kiểm chứng lại số liệu báo cáo.
- Mục đích sử dụng: Đọc hiểu kiến trúc mô phỏng (`lib/sim.py`), phát hiện và sửa 4 lỗi `B1`–`B4`, cài đặt các hàm đánh giá vòng kín/thống kê/cổng phát hành, tinh chỉnh bộ điều khiển `safe_policy_action` và đối chiếu kết quả xuất ra trong `results/`.

## 2. Kiểm chứng độc lập

- Nêu ít nhất một kết quả hoặc quy tắc cổng bạn đã tự kiểm chứng bằng số đo / kiểm thử đơn vị (nếu AI từng gợi ý sai, nêu rõ chỗ sai và cách phát hiện):
  1. **Phát hiện và sửa lỗi nhánh clamping trong `safe_policy_action`:** Khi kiểm thử thử thách mở trên bộ công khai `P2` bằng `python evaluate.py`, phiên bản đầu của `safe_policy_action` chỉ đạt `score = 0.90` (14.1/15.0 điểm) dù không va chạm. Khi viết script kiểm tra trực tiếp từng bước `run_custom_policy_episode` trên `P2` (kịch bản 1, `gap_cut = 2.04 m`), kết quả in ra cho thấy `a_cmd` vẫn vọt xuống `-2.4 m/s²` (`hard_brakes = 1`) vì nhánh `elif ttc_pred < 1.30` đặt `min(a_cmd, -1.92)` nhưng lại bỏ qua nhánh `elif not road_wet: max(a_cmd, -1.92)` khiến gia tốc âm sâu của IDM (`-4.30`) lọt xuống `-2.4`. Sau khi tách `max(a_cmd, -1.92)` thành kiểm tra độc lập cho mọi trạng thái không khẩn cấp trên đường khô và chạy kiểm chứng lại trên cả `P1`, `P2` lẫn 4 kịch bản khắc nghiệt tự tạo (đường ướt `brake_eff = 0.55`, trễ `0.25–0.30 s`, rớt khung `30–35 %`, dừng đột ngột), điểm `evaluate.py` đạt `70.0/70.0` và `0 %` va chạm trên mọi ca thử.
  2. **Kiểm chứng độc lập toàn bộ pipeline:** Tự chạy `python run.py test` (26/26 test đạt), `python run.py all` (`CP1`–`CP5` đạt, khớp `results/release_sheet.json` chọn `v2_staged_patch` -> `PROMOTE`), và `python run.py submit-check`.
