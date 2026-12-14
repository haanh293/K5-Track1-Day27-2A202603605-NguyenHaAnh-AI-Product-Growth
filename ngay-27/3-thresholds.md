# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ phẳng đường giữ chân sau tuần 4 (W4→W6) | ≤ 2 điểm % | > 2 đến 5 điểm % | > 5 điểm % | TỰ TÍNH: xem phép tính L1 | Suy từ churn tháng ≤ 5,63% để đạt LTV/CAC ≥ 3: nếu từ W4 sang W6 vẫn rơi > 5 điểm % thì tốc độ mất người tương đương > 25%/tháng, không thể đạt mức hòa vốn 5,92 tháng. |
| L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | ≥ 30% | 18% đến < 30% | < 18% | TỰ TÍNH: xem phép tính L2; TỰ ĐO: hiệu chỉnh sau 2 chu kỳ từ 14/12/2026, chốt lại ngày 28/12/2026 | Mốc ≥ 30% (khớp gợi ý deck Day 27) cần thiết để kéo chuyển đổi trả tiền đạt > 8,5% nếu ~28% người kích hoạt D1 trả tiền; dưới 18% khiến chuyển đổi tụt dưới vùng đỏ 5%, và mốc sẽ được hiệu chỉnh lại bằng dữ liệu tự đo sau 2 chu kỳ. |
| L3 | Tỷ lệ chi phí AI nhóm dùng nặng ÷ doanh thu/người | < 30% | 30% đến 60% | > 60% | TỰ TÍNH: xem phép tính L3 | Mức < 30% giữ chi phí AI nhóm nặng sát ngưỡng 29.000đ/tháng để hoàn vốn ≤ 6 tháng, còn > 60% kéo lãi gộp xuống dưới 39.600đ/tháng và đẩy payback lên quá 10,6 tháng. |
| O1 | Tỷ lệ chuyển đổi dùng thử → trả tiền | > 8,5% | 5% đến 8,5% | < 5% | NGÀNH: RevenueCat 03/2026 (>115.000 app, deck Day 27) · kiểm tra 14/12/2026 | Benchmark app B2C của RevenueCat 03/2026; dưới 5% nghĩa là cần hơn 20 người dùng thử mới có 1 người trả tiền, dễ đẩy CAC vượt 420.000đ và phình chi phí AI nhóm miễn phí. |
| O2 | Tỷ lệ chi phí AI nhóm miễn phí ÷ doanh thu trả tiền | ≤ 18% | > 18% đến 36% | > 36% | TỰ TÍNH: xem phép tính O2 | Giữ ≤ 18% giúp hoàn vốn CAC (đã gánh free user) không vượt 8 tháng, còn > 36% kéo lãi gộp ròng xuống dưới 35.000đ/paid user và đẩy payback vượt trần 12 tháng. |
| O3 | Tỷ lệ giữ chân người trả tiền sau 12 tháng (M12) | ≥ 45% | 30% đến < 45% | < 30% | TỰ TÍNH: xem phép tính O3; NGÀNH: RevenueCat 03/2026 (>115.000 app, deck Day 27) · kiểm tra 14/12/2026 | Ghép mục tiêu LTV/CAC ≥ 3 (cần M12 ≈ 49,9% nếu churn đều) với top quartile > 30% của RevenueCat; không lấy trung vị 21% đang chật vật làm vùng an toàn vì sẽ lỗ đơn vị với CAC 420.000đ. |
| G1 | Tỷ số LTV / CAC | ≥ 3,0 lần | 1,5 đến < 3,0 lần | < 1,5 lần | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty ở Khối 1 đòi hỏi LTV/CAC ≥ 3 (LTV ≥ 1.260.000đ), còn dưới 1,5 lần (LTV < 630.000đ) đã áp sát mức hòa vốn 1,0 và dễ lỗ ròng khi CAC hoặc chi phí AI tăng. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6 tháng | > 6 đến 12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu Khối 1 yêu cầu hoàn vốn ≤ 6 tháng (lãi gộp ròng ≥ 70.000đ/tháng); vượt 12 tháng nghĩa là lãi gộp ròng tụt dưới 35.000đ/tháng và giam vốn quảng cáo gấp đôi kế hoạch. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH suy ngược từ **Khối 1 · Keeply** ([docs/02](../docs/02-bon-de.md)): giá gói tháng `99.000đ`, chi phí AI TB mỗi người trả tiền `28.000đ/tháng`, chi phí AI top 10% dùng nặng `85.000đ/tháng`, chi phí AI mỗi người miễn phí `2.500đ/tháng`, `CAC = 420.000đ`, mục tiêu `LTV/CAC ≥ 3` và hoàn vốn CAC `≤ 6 tháng`.

### L1 · Độ phẳng đường giữ chân sau tuần 4 (W4→W6)

- Lãi gộp TB mỗi người trả tiền (chưa gánh free user) = `99.000 − 28.000 = 71.000đ/tháng`.
- Muốn đạt `LTV/CAC ≥ 3` với `CAC = 420.000đ`: `LTV tối thiểu = 3 × 420.000 = 1.260.000đ`.
- Thời gian ở lại trung bình tối thiểu = `1.260.000 ÷ 71.000 ≈ 17,75 tháng`.
- Tỷ lệ rời bỏ tháng tối đa (mô hình rơi đều) = `1 ÷ 17,75 ≈ 5,63%/tháng` → tương đương rơi tương đối `≈ 1,33%/tuần` (trên nền W4 khoảng 35%, 2 tuần W4→W6 chỉ rơi khoảng `35% × 2,64% ≈ 0,92 điểm %`; chốt biên Xanh `≤ 2 điểm %` khi đường đang tiến vào vùng phẳng sau D30).
- Thời gian hòa vốn tối thiểu (`LTV/CAC = 1`) = `420.000 ÷ 71.000 ≈ 5,92 tháng` → churn tháng hòa vốn `≈ 1 ÷ 5,92 ≈ 16,9%/tháng`.
- Nếu trong 2 tuần W4→W6 vẫn rơi `> 5 điểm %` (ví dụ từ 35% xuống < 30%): tỷ lệ mất tương đối trong 2 tuần `> 5 ÷ 35 ≈ 14,3%` → tương đương `> 26%/tháng`, thời gian ở lại dưới 4 tháng, không thể đạt mức hòa vốn `5,92 tháng` → chốt Đỏ `> 5 điểm %`, Vàng `> 2 đến 5 điểm %`.

### L2 · Tỷ lệ kích hoạt ngày đầu (D1 Activation)

- Để đạt chuyển đổi dùng thử → trả tiền (`O1`) ở mức Xanh `> 8,5%` (RevenueCat 03/2026), người dùng Keeply hầu như phải trải nghiệm xong ít nhất 1 biên bản thật ngày đầu trước khi chạm trần miễn phí 3 cuộc họp/tháng.
- Giả định ban đầu khoảng `28%` người đã kích hoạt D1 sẽ chuyển sang trả tiền trong 30 ngày (sẽ kiểm chứng và hiệu chỉnh bằng `TỰ ĐO` sau 2 chu kỳ từ `14/12/2026` đến `28/12/2026`):
  - Tỷ lệ kích hoạt D1 tối thiểu để đạt `O1 > 8,5%` = `8,5% ÷ 0,28 ≈ 30,4%` → chốt mốc Xanh `≥ 30%` (khớp mốc gợi ý trên slide *Bộ chỉ số B2C* deck Day 27).
  - Tỷ lệ kích hoạt D1 tối thiểu để `O1` không rơi xuống vùng Đỏ `< 5%` = `5% ÷ 0,28 ≈ 17,9%` → chốt mốc Đỏ `< 18%`, Vàng `18% đến < 30%`.

### L3 · Tỷ lệ chi phí AI nhóm dùng nặng ÷ doanh thu/người

- Lãi gộp tối thiểu mỗi tháng để đạt mục tiêu hoàn vốn `≤ 6 tháng` = `420.000 ÷ 6 = 70.000đ/tháng`.
- Chi phí AI tối đa để đạt mức Xanh = `99.000 − 70.000 = 29.000đ/tháng` → tỷ lệ trên doanh thu = `29.000 ÷ 99.000 ≈ 29,3%` (chốt Xanh `< 30%`, tức `< 29.700đ/tháng`).
- Lãi gộp tối thiểu để nhóm dùng nặng tự hoàn vốn trong giới hạn trần `≤ 12 tháng` = `420.000 ÷ 12 = 35.000đ/tháng` → chi phí AI tối đa = `99.000 − 35.000 = 64.000đ/tháng` → tỷ lệ = `64.000 ÷ 99.000 ≈ 64,6%`.
- Tại mức `60%`: chi phí AI = `0,60 × 99.000 = 59.400đ/tháng` → lãi gộp còn `99.000 − 59.400 = 39.600đ/tháng` → hoàn vốn = `420.000 ÷ 39.600 ≈ 10,61 tháng`. Chốt chặt Đỏ `> 60%` (và Vàng `30%–60%`) để giữ vùng đệm trước trần 12 tháng và khớp khung cảnh báo 0,3 / 0,6 trong deck Day 27. *(Ghi chú từ Khối 1: nhóm 10% dùng nặng đang tốn `85.000đ/tháng`, tức `85.000 ÷ 99.000 ≈ 85,9%`, lãi chỉ còn `14.000đ/tháng` → payback `420.000 ÷ 14.000 = 30 tháng`.)*

### O2 · Tỷ lệ chi phí AI nhóm miễn phí ÷ doanh thu trả tiền

- Lãi gộp mỗi người trả tiền (trước khi gánh free user) = `99.000 − 28.000 = 71.000đ/tháng` (riêng mức này hoàn vốn `420.000 ÷ 71.000 ≈ 5,92 tháng`, chỉ còn dư `1.000đ` dưới mốc 6 tháng).
- Để hoàn vốn thực (đã trừ chi phí AI nhóm miễn phí) giữ trong `≤ 8 tháng`: cần lãi gộp ròng `≥ 420.000 ÷ 8 = 52.500đ/tháng` → dư địa tối đa cho chi phí AI free / mỗi người trả tiền = `71.000 − 52.500 = 18.500đ/tháng` → tỷ lệ trên doanh thu trả tiền = `18.500 ÷ 99.000 ≈ 18,7%` (tương đương tối đa `18.500 ÷ 2.500 = 7,4` người miễn phí/1 người trả tiền) → chốt Xanh `≤ 18%`.
- Để hoàn vốn thực không vượt trần `12 tháng` (gấp đôi mục tiêu): cần lãi gộp ròng `≥ 420.000 ÷ 12 = 35.000đ/tháng` → dư địa tối đa cho chi phí AI free / mỗi người trả tiền = `71.000 − 35.000 = 36.000đ/tháng` → tỷ lệ trên doanh thu trả tiền = `36.000 ÷ 99.000 ≈ 36,4%` (tương đương tối đa `36.000 ÷ 2.500 = 14,4` người miễn phí/1 người trả tiền) → chốt Đỏ `> 36%`, Vàng `> 18% đến 36%`.

### O3 · Tỷ lệ giữ chân người trả tiền sau 12 tháng (M12)

- Từ phép tính `L1`, để đạt `LTV/CAC ≥ 3` (trước gánh free): cần `Lifetime ≥ 1.260.000 ÷ 71.000 ≈ 17,75 tháng` → tỷ lệ rời bỏ tháng tối đa `≈ 1 ÷ 17,75 ≈ 5,63%/tháng`.
- Nếu tỷ lệ rời bỏ ổn định ở `5,63%/tháng`, tỷ lệ còn trả tiền sau 12 tháng = `(1 − 0,0563)^12 ≈ 0,4986 ≈ 49,9%`.
- Do app B2C thường rơi nhanh hơn ở 2–3 tháng đầu rồi phẳng dần về sau, chốt Xanh `≥ 45%` (đủ biên an toàn cho `LTV/CAC ≥ 3`), Vàng `30% đến < 45%` (vẫn trên top quartile `> 30%` của RevenueCat 03/2026 nhưng có nguy cơ trượt mục tiêu LTV/CAC), và Đỏ `< 30%` (vừa dưới top quartile ngành vừa không đủ bù CAC 420.000đ).

### G1 · Tỷ số LTV / CAC

- Mục tiêu công ty (Khối 1): `LTV / CAC ≥ 3,0 lần` → `LTV mục tiêu = 3 × 420.000 = 1.260.000đ` (chốt Xanh `≥ 3,0 lần`).
- Mức hòa vốn đơn vị (`LTV / CAC = 1,0`): `LTV = 1 × 420.000 = 420.000đ`.
- Chốt Đỏ `< 1,5 lần` (`LTV < 1,5 × 420.000 = 630.000đ`, tương đương chưa đầy `630.000 ÷ 71.000 ≈ 8,87 tháng` lãi gộp paid trước chi phí cố định và gánh free user) để chặn sớm trước khi chạm ngưỡng lỗ đơn vị; Vàng `1,5 đến < 3,0 lần`.

### G2 · Thời gian hoàn vốn CAC (CAC Payback)

- Mục tiêu công ty (Khối 1): hoàn vốn `≤ 6 tháng` với `CAC = 420.000đ` → đòi hỏi lãi gộp ròng `≥ 420.000 ÷ 6 = 70.000đ/người trả tiền/tháng` (chốt Xanh `≤ 6 tháng`).
- Giới hạn trần cho app B2C trong deck Day 27 là `< 12 tháng` (gấp đôi mục tiêu công ty) → đòi hỏi lãi gộp ròng `≥ 420.000 ÷ 12 = 35.000đ/người trả tiền/tháng` (chốt Vàng `> 6 đến 12 tháng`, Đỏ `> 12 tháng`).
