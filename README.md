# Hổ Phù · Đấu Tướng Tam Quốc

Game đấu tướng Tam Quốc một file HTML, chơi trực tiếp trên trình duyệt (tối ưu điện thoại): https://bdcc0000-a11y.github.io/ho-phu-dau-tuong/

- 4 thế lực: Ngụy · Thục · Ngô · Quần
- 8 chủ công: Tào Tháo, Tư Mã Ý, Lưu Bị, Gia Cát Lượng, Tôn Quyền, Tôn Sách, Đổng Trác, Viên Thiệu
- 10 chương (mỗi chương 5 ải) + Đấu tự do, save tự động trên trình duyệt (localStorage, khóa `ho-phu-dau-tuong-v1`)

Bản hiện tại: v4.0.1 (2026-12-25) — sửa lộ mật kế úp trong dự báo/AI, Hoàng Cái khổ nhục, chữ nổi mất giáp, badge/AI/pity/text, giáp tiên phong Đấu tự do/Diễn võ, Hạ Hầu Uyên/Lữ Bố. Trước đó v3.9 — dự báo sát thương chạy thử khớp đòn thật (xuyên giáp/2 nhịp/giảm sát thương S/SR), hòa trận khi hết tướng ngang máu, bậc nội tại địch theo chương, đánh lại ải đã qua thưởng giảm (Boss không còn chắc chắn Thông Linh Ấn), hợp thành/phân tách/thu hồi bảo vật, bảo hộ độ hiếm S/SR (30/60 lần rớt tướng), gói đầu thêm 1 mật kế thường, buff chủ công yếu + gợi ý độ khó, lọc hợp kích, âm thanh không trùng + nạp theo hàng đợi ưu tiên, VFX SR dịu hơn. Nền v3.7 Bảo Vật Nâng Thẻ — bỏ cấp thẻ/binh thư; nội tại mở tuần tự bằng Khai Mạch Phù (Bậc I), Thông Linh Ấn (Bậc II), Thiên Mệnh Tỷ (Bậc III), mỗi bậc tốn 1 bảo vật đúng loại, bậc cao hiếm hơn (ải thường 30%/15%/5%, Boss chắc chắn Thông Linh Ấn + 50% Khai Mạch Phù + 15% Thiên Mệnh Tỷ, Đấu tự do 20%/8%/2%; không nguồn nào chắc chắn rớt Khai Mạch Phù; hồ sơ mới 0 bảo vật; thắng ải tự nhận ngẫu nhiên bảo vật chương, không còn màn chọn phần thưởng) — VFX sprite sheet 5 frame cho 64 chiêu S/SR, cut-in điện ảnh theo tier, độ hiếm N/R/S/SR (mỗi phe 12 N · 12 R · 8 S · 8 SR), 64 tướng S/SR chiêu/nội tại độc quyền, 20 mật kế, thiên phú chủ công cấp 13, máu chủ công 17 ở cấp 1 +1 mỗi cấp, gói khởi đầu random 30 tướng N/R các phe + 2 trang bị + 1 mật kế thường (S/SR nhận qua thắng trận, trọng số N 45% · R 35% · S 15% · SR 5%), khóa chủ công, thắng trận có tỷ lệ nhận thẻ mới. Âm thanh thật nhúng sẵn (mở khóa audio theo chuẩn iOS Safari, nút nghe thử Kiếm chém/Chiêu SR/Mật kế trong Cài đặt): kiếm va chạm ghi âm CC0 cho đánh thường/phản đòn; chiêu lửa/sét/băng/hỗ trợ, ultimate SR, triệu hồi, mật kế, tử trận, nút bấm và thắng/thua dùng bản ghi CC0 của Kenney, rubberduck và JaggedStone (xem CREDITS.md), không còn tiếng tổng hợp.


## v4.0.1 — Bậc SSR

- 4 SSR/phe (16 tổng), SR 4/phe, S 8, R 12, N 12; viền SSR đỏ-vàng, lên sân nhấp nháy (tắt khi giảm chuyển động).
- Tỷ lệ rớt tướng N42/R33/S15/SR7/SSR3; bảo hộ mềm S+3%, SR+1,5%, SSR+0,75% mỗi trận thắng không ra; bảo hộ cứng 30/60/90 trận.
- Bậc III: S +1 giáp, SR +1 giáp +1 máu, SSR +2 giáp +1 máu khi vào trận.
