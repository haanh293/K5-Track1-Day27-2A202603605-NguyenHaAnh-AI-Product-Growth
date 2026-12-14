# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 (độ rơi giữ chân W4→W6) > 5 điểm %
- TRONG: 2 đợt đăng ký tuần liên tiếp
- VÀ: mỗi đợt có ≥ 300 tài khoản đăng ký mới (tránh nhiễu đợt nhỏ hoặc tuần nghỉ lễ)
- THÌ: Dừng toàn bộ ngân sách quảng cáo trả phí trong 3 tuần, rút cả đội về phỏng vấn 15 người dùng rời bỏ ở tuần 3–5 và sửa luồng tạo thói quen dùng lại
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo hoặc tung mã khuyến mãi ngắn hạn để bù lượng người rời bỏ

## Luật 2 · L3
- NẾU: L3 (chi phí AI nhóm 10% dùng nặng ÷ doanh thu 99.000đ) > 60% (> 59.400đ/người/tháng)
- TRONG: 4 tuần (1 tháng) liên tiếp
- VÀ: tổng số người trả tiền ≥ 200 tài khoản (nhóm top 10% có ≥ 20 người để tránh lệch do 1–2 tài khoản bất thường)
- THÌ: Giới hạn mức dùng của gói 99.000đ (trần 25 giờ ghi âm/tháng) và tách gói Pro giá cao hơn hoặc tính phí theo giờ vượt mức cho nhóm dùng nặng
- KHÔNG THÌ: Không tăng giá đồng loạt gói 99.000đ cho toàn bộ người dùng khiến 90% người dùng nhẹ rời bỏ để gánh phần lãi bị 10% nhóm nặng ăn mòn

## Luật 3 · O2 ⏹
- NẾU: O2 (tổng chi phí AI nhóm miễn phí ÷ tổng doanh thu trả tiền) > 36%
- TRONG: 1 tháng (4 tuần)
- VÀ: số người trả tiền cuối tháng ≥ 300 tài khoản
- THÌ: Đóng băng toàn bộ chiến dịch quảng cáo kéo đăng ký miễn phí, đồng thời cắt hạn mức gói miễn phí từ 3 xuống 1 cuộc họp/tháng (tối đa 30 phút/cuộc họp) và tắt nén/lưu âm thanh dài hạn cho tài khoản miễn phí
- KHÔNG THÌ: Không tiếp tục đốt tiền quảng cáo chạy theo số lượng đăng ký miễn phí và không hạ chất lượng mô hình AI của người trả tiền để lấy tiền nuôi nhóm miễn phí

## Luật 4 · L2 ⏹
- NẾU: L2 (tỷ lệ kích hoạt ngày đầu D1 Activation) < 18%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 500 tài khoản đăng ký mới
- THÌ: Tạm dừng phát triển mọi tính năng mới trong sprint kế tiếp, tắt các nhóm quảng cáo có tỷ lệ kích hoạt D1 thấp nhất và rút gọn luồng onboarding xuống tối đa 2 bước tới nút ghi âm cuộc họp thật đầu tiên
- KHÔNG THÌ: Không nới lỏng định nghĩa kích hoạt (như tính cả mở app hoặc xem biên bản mẫu) và không mở rộng ngân sách quảng cáo trước khi luồng ngày đầu sửa xong

## Luật 5 · O1
- NẾU: O1 (tỷ lệ chuyển đổi dùng thử → trả tiền) < 5%
- TRONG: 3 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 500 tài khoản dùng thử mới và L2 đang đạt ≥ 30% (đã loại trừ lỗi kích hoạt ngày đầu)
- THÌ: Đưa màn hình nâng cấp (paywall) lên ngay sau biên bản hoàn chỉnh thứ 2, chạy thử nghiệm A/B 2 thông điệp giá trị trên màn hình thanh toán và gọi điện phỏng vấn 10 người dùng miễn phí đã dùng hết 3 cuộc họp nhưng không trả tiền
- KHÔNG THÌ: Không giảm giá phá giá gói 99.000đ xuống dưới mức hoàn vốn 6 tháng và không nới thêm số cuộc họp miễn phí để "nuôi thêm"

## Guardrail

- Khi siết gói miễn phí hoặc đẩy màn hình thu phí lên sớm để tăng tỷ lệ chuyển đổi (`O1`) hoặc giảm chi phí AI nhóm miễn phí (`O2`) theo Luật 3 và Luật 5, tỷ lệ kích hoạt ngày đầu (`L2`) không được giảm quá 5 điểm % so với tuần trước hoặc tụt xuống dưới 30%, và tỷ lệ yêu cầu hoàn tiền trong 7 ngày đầu không được vượt 3%; vượt mức đó thì thay đổi không tính là thắng và phải hoàn tác ngay.
- Khi tối ưu chi phí AI (`L3`, `O2`) bằng cách chuyển mô hình nhẹ hơn hoặc giới hạn độ dài xử lý, tỷ lệ biên bản bị người dùng báo lỗi/sửa lại không được vượt 5% và độ rơi giữ chân sau tuần 4 (`L1`) không được tăng quá 2 điểm %; vượt mức đó phải quay lại cấu hình mô hình cũ.
