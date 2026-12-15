# Báo cáo & Phiếu phát hành v2 · Lab Day 28 (Buổi 13)

- **MSHV:** 2A202603998
- **Họ và tên:** Trần Duy Mạnh
- **Lớp (L3/L4):** L3

## 1. Dự đoán

Điền 5 dự đoán **trước khi** chạy `python run.py all` (kiểm tra bằng `python run.py check CP0`):

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Bộ nhận thức `det-v2` có độ trễ trung bình ~27 ms (nhỏ hơn ngân sách 33,3 ms ở 30 Hz). Khi phát lại theo thời gian thực trên cảnh đông người, tỷ lệ rớt khung có bằng 0 % không? | Không. Độ trễ trung bình 27 ms không đảm bảo độ trễ đuôi (p95/p99) ở cảnh đông người nằm dưới 33,3 ms; các khung có nhiều đối tượng sẽ vọt qua ngưỡng 33,3 ms và gây rớt khung thực tế > 0 %. |
| 2 | Planner `EgoMLP` chỉ đọc lịch sử tốc độ 1,5 s qua của chính robot (không nhìn vật cản) sẽ xếp hạng cao hay thấp trên sai số L2 vòng hở? Và chuyện gì xảy ra khi cho tự cầm lái vòng kín? | Trên vòng hở, `EgoMLP` sẽ xếp rất cao (ADE rất thấp) nhờ tận dụng tương quan tự hồi quy (shortcut từ lịch sử tốc độ trên đa số khung đi thẳng đều). Nhưng khi chạy vòng kín, vì không phản ứng với vật cản cắt ngang nên sẽ đâm va chạm hàng loạt và rớt xuống cuối bảng. |
| 3 | Nếu giữ nguyên chuyển động đã ghi của xe bám đuôi trong log (phát lại không phản ứng), planner an toàn phanh sớm trước người đi bộ sẽ gặp hiện tượng gì? | Xe bám đuôi trong log vẫn giữ nguyên quỹ đạo/tốc độ cũ mà không giảm tốc theo robot đang phanh sớm, dẫn đến các vụ va chạm từ phía sau giả (false-positive rear-end crashes) khiến planner an toàn bị đánh rớt oan. |
| 4 | Chạy thử 30 lượt đêm mưa không xảy ra va chạm nào (`0/30`): có đủ bằng chứng kết luận xác suất va chạm dưới 1 % ở mức tin cậy 95 % không? | Không đủ. Theo quy tắc 3/N ở mức tin cậy 95 %, với `N = 30` lượt không lỗi thì cận trên xác suất lỗi vẫn tới khoảng `3/30 = 10 %` (cao gấp 10 lần ngưỡng 1 %). |
| 5 | Khi huấn luyện bù dữ liệu vòng kín bằng thuật toán DAgger (`PercMLP_plus`), sai số L2 vòng hở so với nhật ký người lái sẽ giảm (tốt hơn) hay tăng (kém hơn) so với `PercMLP`? | Sai số L2 vòng hở có thể tăng nhẹ (kém hơn một chút trên phân phối log người lái) vì `PercMLP_plus` được huấn luyện thêm trên trạng thái phục hồi vòng kín (on-policy DAgger) thay vì khớp thuần quỹ đạo log tự nhiên, nhưng đổi lại điểm an toàn vòng kín sẽ vượt trội. |

## 2. Phát lại nhật ký và kiểm toán lát cắt (CP1 · Chặng 1 của Phiếu phát hành)

- Trường còn thiếu trong thẻ kê khai lỗi (`incomplete_manifest`): `calib_id` — hậu quả nếu thiếu trường này: không thể truy vết bộ tham số hiệu chuẩn cảm biến/camera đã dùng khi phát lại hoặc khi đối chiếu sai số hình học giữa các lần chạy (`reproducibility` và điều tra sự cố ngoài hiện trường bị đứt gãy).
- Độ trễ trung bình của `det-v2` = `27.30` ms (`27.296588` ms, dưới ngưỡng 33,3 ms), nhưng tỷ lệ rớt khung thời gian thực `v2_frame_drop_rate` = `0.15` (`15.0 %`, do đuôi phân phối độ trễ ở khung đông người vượt quá 33,3 ms ở 30 Hz).
- Lát cắt bị suy giảm trên `det-v2`: `day_occluded` (mức thay đổi Recall = `-0.063`, tức giảm `6.3` điểm % trong khi `night_rain` tăng `+0.501`).

## 3. Vòng hở so với Vòng kín (CP2 · Chặng 2)

- Hạng 1 vòng hở (L2 thấp nhất): `EgoMLP` (`ADE` = `0.03156` m) · Hạng 1 vòng kín: `PercMLP_plus` (`score` = `1.000`, xếp trên `SafeRule` với `score` = `0.983333`).
- Hệ số tương quan hạng Spearman `spearman_goodness_corr` = `-0.20`. Giải thích cơ chế shortcut của `EgoMLP` và lệch phân phối trạng thái (*covariate shift*) của `PercMLP` (đối chiếu `results/fig_cp2_open_vs_closed.png`): `EgoMLP` chỉ học đường tắt tự hồi quy từ lịch sử vận tốc 1,5 s của chính robot (bỏ qua hoàn toàn khoảng cách và vận tốc vật cản), nên đạt `ADE = 0.03156` m cực thấp trên đa số cửa sổ đi thẳng đều trong log nhưng đâm `20 %` (`crash_rate = 0.20`, `score = 0.659261`) khi vào vòng kín có vật cản cắt ngang. Ngược lại, `PercMLP` học bắt chước (BC) trên log lái êm nên bị trần phanh yếu (`max -0.68 m/s²`), lại chỉ được huấn luyện trên phân phối trạng thái an toàn; khi chạy vòng kín gặp độ trễ/sai số nhỏ làm trạng thái trôi vào vùng cắt ngang sát (*covariate shift*), mô hình không đủ lực phanh để hồi phục và va chạm `40 %` (`score = 0.49`).

## 4. Kịch bản và Tác nhân phản ứng (CP3 · Chặng 4–5)

- Số va chạm đuôi giả được loại bỏ khi chuyển từ `replay` sang `reactive`: `58` lượt (từ `58/60` va chạm đuôi giả ở `replay` xuống `0/60` ở `reactive`).
- Độ bao phủ miền vận hành của 90 đoạn log tự nhiên: `9` / 20 ô (`coverage_ratio` = `0.45`, còn trống `11` ô).
- Tỷ lệ ô va chạm trên lưới cắt ngang 30 biến thể: `PercMLP` = `1.0` (`100 %`, `critical_gap = inf` ở cả 5 mức trễ `0–300 ms`) so với `PercMLP_plus` = `0.0` (`0 %`, `critical_gap = 1.4 m` ổn định ở mọi mức trễ) (`results/fig_cp3_cutin_grid.png`).

## 5. Thống kê Wilson, Oracle Substitution và Cổng phát hành (CP4–CP5 · Chặng 3, 6 và 7)

- Khoảng tin cậy Wilson 95 % trên 60 kịch bản ghép cặp: `v1` = `[0.7389, 0.9190]` (`rate = 0.85`), `v2_monolith` = `[0.3157, 0.5590]` (`rate = 0.4333`), `v2_staged_patch` = `[0.9114, 0.9971]` (`rate = 0.9833`); khoảng **Scene-Cluster Bootstrap 95 %** của `v2_staged_patch` = `[0.9500, 1.0000]`; số cặp bất đồng (`discordant_pairs`) = `10` (`v2_only = 9`, `v1_only = 1`, `net_gain_rate = +0.1333`).
- Cận trên xác suất va chạm khi 0/30 lượt lỗi (`rule_of_three_upper_bound`) = `0.095034` (`~9.50 %`).
- Kết quả **Oracle Substitution** trên dữ liệu MSHV của bạn: nút thắt số 1 là khối `perception` (mức tăng thành công `+0.266667`, tức `+26.7` điểm %; đứng trên `planner` `+0.183333` và `delay` `-0.066667`).
- Tham số **lá chắn an toàn (`tune_safety_shield`)** bọc `PercMLP`: `shield_ttc_s` = `1.1` s, `shield_brake` = `1.6` m/s² → tỷ lệ va chạm trên 36 kịch bản kiểm tra tách riêng (*held-out*) giảm xuống `0.0` (điểm vòng kín = `1.0`).
- **Quyết định cuối cùng của Cổng phát hành 6 quy tắc (`results/release_sheet.json`):**
  - `v2_monolith`: quyết định = `ROLLBACK`, các quy tắc bị chặn = `R2_realtime_latency`, `R3_slice_non_regression`, `R4_closed_loop_wilson`, `R5_scenario_grid_safety`, `R6_latency_robustness`.
  - `v2_dagger_only`: quyết định = `HOLD`, các quy tắc bị chặn = `R2_realtime_latency`, `R3_slice_non_regression`, `R4_closed_loop_wilson`, `R6_latency_robustness`.
  - `v2_staged_patch`: quyết định = `PROMOTE`, các quy tắc bị chặn = không có (`passed_all = true`).
  - Phương án được chọn triển khai `selected_candidate` = `v2_staged_patch` (`action` = `PROMOTE`).
- Đường cong `latency_stress_curve` trong `results/cp5_release_gate.json` (thành công của `v1`, `v2` chưa vá và `v2` đã vá ở `0 / 100 / 200 ms`) bạn đo được là: `v1 = [0.85, 0.85, 0.85]`, `v2_unpatched_det = [0.6167, 0.6167, 0.6167]`, `v2_patched = [0.9833, 0.9833, 0.9833]` (`v2_unpatched_drop_0_to_200ms = 0.0`). Đường cong này phẳng hoàn toàn trong dải `0–200 ms`, vì mức trễ truyền lệnh thêm tối đa `200 ms` vẫn nằm trong biên an toàn khoảng cách/TTC của các planner ở hành lang này; các ca hỏng của `v2` chưa vá đến từ bỏ sót/trễ nhận diện ban đầu của `det-v2` trên cảnh che khuất (`day_occluded`) chứ không phải do `200 ms` trễ truyền lệnh. Quy tắc `R6` đạt KHÔNG đủ để kết luận hệ thống chịu được độ trễ lớn hơn: `R6` chỉ đóng vai trò cổng an toàn dự phòng cho ngưỡng `200 ms`, còn khi độ trễ thực tăng lên cỡ `300–400 ms` trở lên hoặc gặp khoảng hở cắt ngang hẹp/tốc độ cao thì tỷ lệ va chạm mới bắt đầu tụt mạnh.
- Bốn lỗi cài sẵn `B1`, `B2`, `B3`, `B4` đã sửa ở đâu và nếu để sót sẽ làm sai lệch phiếu phát hành thế nào?
  1. `B1` (`realtime_drop_rate` ở `starter/replay.py`): lỗi cũ so sánh `mean(lat) > 33.3` nên báo `0.0` dù `15 %` khung đông người vượt `33.3 ms`; nếu sót sẽ cho qua quy tắc `R2_realtime_latency` một cách sai lầm.
  2. `B2` (`closed_loop_score` ở `starter/open_vs_closed.py`): lỗi cũ chỉ trừ `0.25` khi va chạm thay vì nhân hệ số `0.0`; nếu sót sẽ thổi phồng điểm vòng kín của `ConstVel`/`EgoMLP`/`PercMLP` và che giấu hiện tượng đảo ngược thứ hạng.
  3. `B3` (`rule_of_three_upper_bound` ở `starter/diagnosis.py`): lỗi cũ trả `0.0` khi `0/30` va chạm; nếu sót sẽ tạo ảo giác an toàn tuyệt đối (`0 %`) trong khi cận trên 95 % thực tế tới `9.5 %`.
  4. `B4` (`stress_degradation_drop` ở `starter/release_gate.py`): lỗi cũ đảo dấu (`success_200ms - success_0ms`); nếu sót sẽ báo số âm khi hiệu năng tụt, làm hiểu ngược chiều suy giảm dưới stress độ trễ.

## 6. Đối chiếu dự đoán, giải thích và lộ trình khắc phục

- Đối chiếu 5 dự đoán ở mục 1 với kết quả sau khi chạy `python run.py all` (dự đoán nào đúng, nào lệch, và vì sao, dựa trên số đo từ dữ liệu `MSHV` của bạn):
  1. **Câu 1 (Đúng):** Độ trễ trung bình `det-v2` là `27.30 ms < 33.3 ms`, nhưng `v2_frame_drop_rate = 0.15` (`15 %` khung rớt) do độ trễ đuôi tăng mạnh trên cảnh đông người.
  2. **Câu 2 (Đúng):** `EgoMLP` đứng hạng 1 vòng hở (`ADE = 0.03156 m`) nhờ shortcut theo lịch sử tốc độ, nhưng xuống hạng 3 vòng kín (`score = 0.6593`, `crash_rate = 20 %`), bị đảo ngôi bởi `PercMLP_plus` (`score = 1.00`) với `spearman_goodness_corr = -0.20`.
  3. **Câu 3 (Đúng):** Ở chế độ `replay`, xe sau không phản ứng gây `58` vụ va chạm đuôi giả trên `60` kịch bản khi `SafeRule` phanh sớm; chuyển sang `reactive` thì toàn bộ `58` vụ này biến mất (`0` va chạm đuôi).
  4. **Câu 4 (Đúng):** Với `0/30` va chạm, cận trên 95 % là `0.0950` (`9.5 %`), lớn gấp gần 10 lần ngưỡng `1 %`, không thể kết luận rủi ro `< 1 %`.
  5. **Câu 5 (Đúng):** `PercMLP_plus` (DAgger) có `ADE = 0.6281 m` — thấp hơn `PercMLP` (`0.9265 m`) trong bộ log kiểm tra này nhưng vẫn cao hơn hẳn `EgoMLP` (`0.0316 m`) và `ConstVel` (`0.2566 m`) vì chính sách ưu tiên phản ứng phanh giữ an toàn thay vì bám mượt quỹ đạo log tự nhiên; bù lại vòng kín đạt `1.000` (`0 %` crash).
- Giải thích vì sao phát lại cứng (`replay`) có thể loại nhầm cả planner an toàn, và giới hạn lực phanh của `PercMLP` ảnh hưởng thế nào đến kết quả: Trong `replay`, các tác nhân xung quanh chạy lại đúng vận tốc/quỹ đạo cũ trong log mà không phản ứng với hành động mới của robot. Khi một planner an toàn như `SafeRule` phanh sớm để nhường người đi bộ cắt ngang, xe phía sau trong log vẫn giữ nguyên tốc độ cũ và đâm vào đuôi robot, tạo ra `58` va chạm giả (`reactive_rear_collisions = 0`) khiến planner an toàn bị loại oan. Trong khi đó, `PercMLP` bị giới hạn trần phanh `-0.68 m/s²` học từ log lái êm, nên khi gặp ca cắt ngang sát (`gap_cut = 1.4–3.4 m`) trên lưới 30 biến thể không đủ lực giảm tốc và va chạm `100 %` (`30/30` ô), cho tới khi được bọc thêm lá chắn an toàn (`shield_ttc_s = 1.1 s`, `shield_brake = 1.6 m/s²`) hoặc thay bằng `PercMLP_plus` (`0 %` va chạm).
- Giải thích vì sao 90 đoạn log tự nhiên chỉ phủ chưa tới nửa miền vận hành, và ý nghĩa của số cặp bất đồng (`discordant_pairs`): Dữ liệu thu thập ngoài thực tế thường tập trung quanh dải vận hành êm (khoảng hở trung bình–lớn, tốc độ ổn định) và rất hiếm ca cắt ngang sát ở tốc độ cao, nên 90 đoạn log chỉ lấp được `9/20` ô (`45 %`), bỏ trống `11/20` ô biên nguy hiểm — buộc phải dùng mô phỏng sinh lưới kịch bản để phủ kín các ô còn thiếu. Trong đối chiếu ghép cặp `v1` vs `v2_staged_patch`, `discordant_pairs = 10` (`v2_only = 9`, `v1_only = 1`) cho biết hai phiên bản thực chất chỉ khác nhau ở `10/60` kịch bản quyết định (cải thiện ròng `+13.3 %`), đồng thời chỉ ra đúng `1` ca `v1_only` mà `v2_staged_patch` bị trượt để kỹ sư mở log phân tích riêng thay vì nhìn mỗi tỷ lệ trung bình.
- Lộ trình khắc phục đề xuất trước lần phát hành tiếp theo (cần thu thêm dữ liệu lát cắt nào, chạy thử song song ở chế độ bóng *shadow mode* ra sao, và khi nào mới cần lo về độ trễ truyền lệnh):
  1. **Thu dữ liệu & tối ưu nhận thức:** Bổ sung dữ liệu huấn luyện/hard-negative cho lát cắt `day_occluded` (nơi `det-v2` tụt `6.3` điểm %) và các ô còn trống (`11/20` ô biên cắt ngang sát, tốc độ cao), đồng thời lượng tử hoá/tối ưu inference để giảm độ trễ đuôi của `det-v2` xuống dưới `33.3 ms` tại p99 (`frame_drop_rate <= 2 %`).
  2. **Triển khai theo giai đoạn & *shadow mode*:** Đưa `v2_staged_patch` (hoặc bản vá nhận thức mới) chạy song song ở chế độ bóng (*shadow mode* — nhận cùng luồng cảm biến và ghi log dự đoán/lệnh phanh nhưng chưa cấp quyền điều khiển robot, vẫn để `v1` hoặc lá chắn an toàn cầm lái) trên toàn đội 20 robot để theo dõi riêng các ca `day_occluded` và cặp bất đồng trước khi mở *canary rollout*.
  3. **Ngưỡng lo ngại độ trễ truyền lệnh:** Dù `0–200 ms` hiện cho đường cong phẳng, cần tiếp tục stress-test ở mức trễ `>= 300–400 ms` kết hợp cảnh đông người/mặt đường trơn trượt và trễ nhận diện; khi tổng trễ (nhận thức + truyền lệnh) vượt quá quỹ thời gian TTC tối thiểu tại tốc độ hành trình, độ trễ truyền lệnh sẽ trở thành nguyên nhân gây va chạm trực tiếp và phải giới hạn tốc độ trần hoặc giảm chu kỳ điều khiển.
