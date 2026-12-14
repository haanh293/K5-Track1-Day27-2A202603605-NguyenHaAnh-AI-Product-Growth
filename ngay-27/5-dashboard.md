# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply (App AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Độ phẳng đường giữ chân sau tuần 4 (W4→W6) · hiện 7 điểm % (Đợt 3: W4 20% → W6 13%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ phẳng đường giữ chân sau tuần 4 (W4→W6) | 7 điểm % (Đợt 3: 20% − 13%; Đợt 1–2: 2 điểm %) | ≤ 2 / > 2–5 / > 5 điểm % | TỰ TÍNH | O3, G1 · 6–10 tháng | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | 34% (4.080 ÷ 12.000) | ≥ 30% / 18%–< 30% / < 18% | TỰ TÍNH / TỰ ĐO | O1, L1 · 1–4 tuần | XANH |
| BÁO SỚM | L3 | Tỷ lệ chi phí AI nhóm dùng nặng ÷ doanh thu/người | chưa tách log tháng đầu (Khối 1: 85.000 ÷ 99.000 = 85,9%) | < 30% / 30%–60% / > 60% | TỰ TÍNH | G2, G1 · 4–8 tuần | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi dùng thử → trả tiền | 5,1% (Khối 2) | > 8,5% / 5%–8,5% / < 5% | NGÀNH | G2, G1 · 2–6 tuần | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ chi phí AI nhóm miễn phí ÷ doanh thu trả tiền | 37,3% ((9.000 × 2.500) ÷ (610 × 99.000)) | ≤ 18% / > 18%–36% / > 36% | TỰ TÍNH | G2, G1 · 2–4 tuần | ĐỎ |
| VẬN HÀNH | O3 | Tỷ lệ giữ chân người trả tiền sau 12 tháng (M12) | chưa đủ 12 tháng | ≥ 45% / 30%–< 45% / < 30% | TỰ TÍNH / NGÀNH | G1 · 3–6 tháng | XÁM |
| KẾT QUẢ | G1 | Tỷ số LTV / CAC | chưa đủ chu kỳ churn dài hạn | ≥ 3,0 / 1,5–< 3,0 / < 1,5 lần | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (CAC Payback) | 12,3 tháng (420.000 ÷ 34.115đ lãi gộp ròng/paid) | ≤ 6 / > 6–12 / > 12 tháng | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 (W4→W6) > 5 điểm % TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 300 đăng ký THÌ dừng toàn bộ quảng cáo trả phí 3 tuần, phỏng vấn 15 khách bỏ ở W3–W5 sửa giữ chân KHÔNG THÌ không đổ thêm quảng cáo hay khuyến mãi để bù người rời bỏ.
2. NẾU L3 (AI nhóm 10% dùng nặng ÷ 99.000đ) > 60% TRONG 4 tuần liên tiếp VÀ ≥ 200 người trả tiền THÌ giới hạn 25 giờ ghi âm/tháng ở gói 99.000đ và tách gói Pro cho nhóm nặng KHÔNG THÌ không tăng giá đồng loạt gói 99.000đ làm mất 90% người dùng nhẹ.
3. ⏹ NẾU O2 (AI nhóm miễn phí ÷ doanh thu trả tiền) > 36% TRONG 1 tháng VÀ ≥ 300 người trả tiền THÌ đóng băng quảng cáo kéo đăng ký miễn phí, cắt gói miễn phí còn 1 cuộc họp/tháng (tối đa 30 phút) KHÔNG THÌ không tiếp tục đốt quảng cáo theo lượt miễn phí hay hạ chất lượng AI của người trả tiền.
4. ⏹ NẾU L2 (D1 Activation) < 18% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 500 đăng ký THÌ tạm dừng tính năng mới trong sprint tới, tắt nhóm quảng cáo D1 kém và rút gọn onboarding còn ≤ 2 bước KHÔNG THÌ không nới lỏng định nghĩa kích hoạt hay tăng quảng cáo trước khi sửa xong ngày đầu.
5. NẾU O1 (dùng thử → trả tiền) < 5% TRONG 3 tuần liên tiếp VÀ mỗi tuần ≥ 500 dùng thử cùng L2 ≥ 30% THÌ đưa paywall lên sau biên bản thứ 2, A/B test thông điệp giá trị và gọi 10 khách miễn phí hết 3 lượt KHÔNG THÌ không giảm giá phá giá gói 99.000đ hay nới thêm lượt miễn phí.

- GUARDRAIL: Khi siết gói miễn phí/paywall đẩy O1 hoặc giảm O2, L2 không giảm quá 5 điểm % hay tụt dưới 30% và tỷ lệ hoàn tiền 7 ngày không vượt 3%; khi tối ưu chi phí AI (L3, O2), tỷ lệ biên bản lỗi không vượt 5% và L1 không tăng quá 2 điểm %.
- LUẬT CHẠY ĐẦU TIÊN: Luật 3 ⏹ (cho O2), vì tháng đầu (Khối 2) có 9.000 người dùng miễn phí và 610 người trả tiền đẩy O2 lên 37,3% (22,5 triệu ÷ 60,39 triệu), vượt ngưỡng đỏ > 36% trong đủ 1 tháng với cỡ mẫu 610 ≥ 300. Lưu ý Luật 1 ⏹ chưa chạy vì L1 mới đỏ ở 1 đợt (Đợt 3: 7 điểm %; Đợt 1–2 vẫn 2 điểm %), chưa đủ 2 đợt liên tiếp; Luật 2 chờ log tách top 10% ngày 28/12/2026 để xác nhận mức Khối 1 (85,9%).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Độ phẳng đường giữ chân W4→W6 của Đợt 4 | ≤ 2 điểm % | Báo cáo cohort W0–W6 tách theo kênh (organic vs quảng cáo) xuất từ bảng sự kiện app + bản tổng hợp 15 cuộc phỏng vấn người bỏ ở W3–W5 (`cohort-w6-channel-report.csv`) | FIX: dừng toàn bộ quảng cáo đại trà theo Luật 1 ⏹, thu hẹp tệp về nhóm họp hằng ngày và sửa luồng giữ chân tuần 2–4 |
| Ngày 60 | O2 · Tỷ lệ chi phí AI nhóm miễn phí ÷ doanh thu trả tiền | ≤ 18% | Hóa đơn API AI tháng 2 đã gắn `user_id` tách riêng free/paid/top 10% đối chiếu báo cáo cổng thanh toán (`ai-cost-reconciliation-m2.csv`) | PIVOT: bỏ gói miễn phí vĩnh viễn, chuyển sang dùng thử có thời hạn 7 ngày (gắn thẻ) hoặc tính phí theo mức dùng |
| Ngày 90 | G2 · Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6 tháng | Bảng đối soát kinh tế đơn vị 90 ngày (CAC quảng cáo theo kênh, doanh thu thực thu, hóa đơn AI tổng hợp) do Founder và Finance ký xác nhận (`unit-economics-d90.xlsx`) | KILL: dừng mô hình B2C cá nhân 99.000đ/tháng, chuyển trục sang bán gói B2B theo công ty hoặc ngừng dự án |

- KILL CRITERIA: Đến ngày 14/03/2027 (Ngày 90), nếu thời gian hoàn vốn CAC (G2) vẫn > 12 tháng hoặc độ rơi giữ chân W4→W6 (L1) của 2 đợt gần nhất vẫn > 5 điểm % thì dừng toàn bộ chi tiêu tăng trưởng B2C cá nhân và chuyển trục sang B2B hoặc ngừng dự án.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · Tỷ lệ chi phí AI nhóm dùng nặng ÷ doanh thu/người | Gắn `user_id` vào log API speech-to-text/LLM và đối chiếu cổng thanh toán để đo hằng tuần nhóm top 10% của tháng thực tế (Khối 2 chưa tách số này, mới có mức tham chiếu Khối 1 là 85,9%) | 28/12/2026 |
| O3 · Tỷ lệ giữ chân người trả tiền sau 12 tháng (M12) | Dựng bảng cohort gia hạn tháng từ lịch sử giao dịch cổng thanh toán và chờ đợt trả tiền đầu tiên chạy đủ 12 chu kỳ thu phí | 14/12/2027 |
| G1 · Tỷ số LTV / CAC | Đo tỷ lệ rời bỏ tháng ổn định của ít nhất 3 đợt người trả tiền liên tiếp và phân bổ chính xác chi phí AI nhóm miễn phí theo từng kênh quảng cáo | 14/03/2027 |
