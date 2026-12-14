# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân người dùng tự cài app Keeply và tự bấm thanh toán gói tháng 99.000đ trực tiếp trên app (không qua doanh nghiệp hay bên trung gian).
- Ai dùng: Chính cá nhân người trả tiền (cùng nhóm người dùng gói miễn phí 3 cuộc họp/tháng) tự mở app ghi âm cuộc họp và đọc biên bản hằng tuần — người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối app trực tiếp tới cá nhân; chúng tôi sở hữu trực tiếp bề mặt ứng dụng, tài khoản, dữ liệu ghi âm/biên bản và quan hệ thanh toán với người dùng cuối.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ cá nhân tự trả gói 99.000đ/tháng, người mở app ghi biên bản hằng tuần chính là người trả tiền, và không có bên trung gian nên chúng tôi chạm trực tiếp người dùng cuối qua app Keeply và dữ liệu sử dụng của họ.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa ★ | Đo được hôm nay | Bảng sự kiện hoàn tất biên bản họp theo từng đợt đăng ký tuần (cohort W0–W7) trên hệ thống product analytics của app. |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Log đăng ký tài khoản mới đối chiếu với sự kiện xuất biên bản họp thật đầu tiên trong 24 giờ trên bảng sự kiện của app. |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Chưa đo được, làm được trong 2 tuần | Khối 1 mới có mức trung bình tháng của top 10% dùng nặng (85.000đ / 99.000đ); để đo hằng tuần theo từng tài khoản cần gắn `user_id` vào log API speech-to-text/LLM và nối hóa đơn nhà cung cấp AI với cổng thanh toán. |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Báo cáo phễu đăng ký dùng thử/miễn phí đối chiếu với giao dịch thu phí thành công lần đầu trên cổng thanh toán (App Store / Google Play / Stripe). |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa đo được, làm được trong 2 tuần | Cần dựng bảng cohort gia hạn tháng từ lịch sử giao dịch cổng thanh toán trong 2 tuần; tuy nhiên dữ liệu M12 thực tế chỉ có sau khi sản phẩm chạy đủ 12 chu kỳ thu phí. |
| LTV / CAC · thời gian hoàn vốn (Day 24) | Chưa biết cách đo | Khối 1 có CAC (420.000đ), giá (99.000đ) và chi phí AI cơ bản để ước tính payback sơ bộ, nhưng chưa biết cách đo LTV thực tế và phân bổ chính xác chi phí AI nhóm miễn phí theo từng kênh khi sản phẩm mới chạy tháng đầu chưa đủ lịch sử rời bỏ dài hạn. |
