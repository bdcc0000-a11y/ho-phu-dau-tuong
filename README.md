# Hổ Phù · Đấu Tướng Tam Quốc (v4.8.0 — GitHub Pages Edition)

## v4.8.0 — Thiên phú buff riêng phe của Chủ công

- Mỗi Chủ công đổi 2–3 kỹ năng thiên phú bậc cao thành buff riêng cho tướng cùng phe của mình: Tào Tháo/Tư Mã Ý buff tướng phe Ngụy, Lưu Bị/Gia Cát Lượng buff tướng phe Thục, Tôn Quyền/Tôn Sách buff tướng phe Ngô, Đổng Trác/Viên Thiệu buff tướng phe Quần hùng. Cộng kỹ năng vốn đã buff phe, mỗi Chủ công có 3–4 kỹ năng buff phe mình (giáp, hồi máu, giảm hồi chiêu, hết bỏng/đóng băng, tăng máu tối đa), mô tả ghi rõ "tướng phe X".
- Bộ bài trộn phe không bị phạt chỉ số: tướng phe khác giữ nguyên, chỉ không nhận phần buff phe. Save cũ giữ nguyên điểm/bậc đã học, chỉ nội dung kỹ năng đổi. AI địch hưởng buff phe mình tương tự khi thiên phú đủ bậc.
- Mô phỏng AI đấu AI cùng hạt giống: đội thuần phe 149/240 so với 147/240 ở v4.7.0, đội trộn phe 126/240 so với 135/240; Boss 1 đội khởi đầu giữ nguyên 108/120 ở cả hai bản (kỹ năng buff phe nằm bậc cao, đầu game chưa mở).

## v4.7.0 — Mỗi Chủ công thêm 6 kỹ năng thiên phú + ảnh bảo vật vẽ tay

- Mỗi Chủ công thêm 6 kỹ năng thiên phú riêng theo điển tích, chia đều 3 cây: mỗi cây thêm bậc 7 và bậc 8 tông sư (song hiệu ứng), tổng mỗi cây 8 bậc, mỗi Chủ công 24 kỹ năng. Cây hiển thị 3 nhánh × 8 bậc icon riêng dây nối, bậc tông sư viền vàng.
- Giữ cấp tối đa 13 / 12 điểm: đào sâu một cây tới bậc 8 tốn 8 điểm, còn 4 điểm cây khác. Học đủ 3 bậc đầu mở bậc cao, đủ 6 bậc mở bậc tông sư. Save cũ giữ nguyên điểm/bậc đã học, kỹ năng mới nằm bậc thêm phía dưới.
- AI địch chương cao đào sâu cây chính tới bậc 7–8 (Boss cuối bậc 8), Đấu tự do gương điểm, Diễn võ tắt thiên phú như cũ. Mô phỏng sâu cây mới 170/320 so với phân bổ cũ 168/320.
- Ba bảo vật có ảnh vẽ tay riêng: Khai Mạch Phù phù ngọc xanh, Thông Linh Ấn ấn rồng vàng, Thiên Mệnh Tỷ ngọc tỷ đỏ-vàng (`assets/img/gem0-2.webp`, preload). Kho bảo vật gọn 3 thẻ hình lớn + số lượng + mở nội tại thứ mấy, hợp thành/phân tách nút hình gọn vừa màn hình. Chi tiết thẻ mục úp skill hiện hình bảo vật + số đang có, chữ tối thiểu.

## v4.6.4 — Cây thiên phú có hình skill từ trên xuống

- Màn Thiên phú thành cây kỹ năng thật: 3 nhánh dọc cạnh nhau, gốc nhánh ghi tên + tiến độ x/6, mỗi bậc là nút tròn (3 bậc cao hình thoi) có icon skill riêng, nối bằng đường dây sáng từ trên xuống.
- Trạng thái rõ: đã học xanh ngọc kèm dấu tích, học được đỏ son viền vàng nhấp nháy kèm dấu +, chưa mở khóa mờ kèm khóa và điều kiện. Chạm nút mở tấm chi tiết tên/mô tả/trạng thái, nút Học tốn 1 điểm ngay trong tấm.
- Điện thoại 375×667 thấy đủ 3 nhánh × 6 bậc trong một màn, đầu màn gọn tên/cấp/điểm còn lại/phân bổ lại, chữ khít khung không cắt.
- Giữ nguyên cơ chế 12 điểm, 3 nhánh, học đủ 3 bậc đầu mở 3 bậc cao, save cũ, cheat và logic trận.

## v4.6.3 — Hàng nút dưới màn chính đẹp chuẩn một hàng

- Năm nút Bộ bài · Đồ giám · Thiên phú · Khác · TIẾP TỤC/CHIẾN NGAY cùng một hàng, cùng chiều cao; bốn nút phụ bằng nhau, nút chính rộng hơn, đỏ son nổi bật.
- Icon trên, chữ dưới một dòng duy nhất (Thiên phú không còn xuống hai dòng), căn giữa khít khung ở 375px; chấm đỏ điểm Thiên phú nằm góc trên phải, không đè icon/chữ.
- Sơn mài đen–đỏ son viền vàng, hiệu ứng chạm nhẹ, safe-area Safari; chức năng, cheat, save và logic giữ nguyên.

## v4.6.2 — UI menu còn sót + căn chữ khít khung toàn game

- Popup (Trợ giúp Binh pháp, Đại thắng/Bại trận, Cài đặt, chi tiết thẻ, Đấu tự do) sơn mài đen–đỏ son viền vàng khớp menu; nút Trợ giúp hết chữ vàng trên nền vàng, chữ xuống dòng vừa khung.
- Đồ giám, dải chương Chiến dịch, chip sảnh có trận đang lưu hết lệch tông/cắt mép.
- Rà toàn game: chữ trong ô/nút/chip/thẻ căn khít, không tràn/cắt/lệch ở 375×667; bố cục mỗi màn gọn trong 1 màn hình, danh sách dài cuộn trong khung riêng.

## v4.6.1 — UI menu sơn mài Tam Quốc

- Làm lại giao diện toàn bộ menu theo phong cách sơn mài đen-đỏ son, viền vàng kim, ấn triện đỏ, tiêu đề serif vàng: màn tiêu đề, màn chính Chủ công, chọn Chủ công, chọn trận/bản đồ chương, Bộ bài chia đôi, Đồ giám, Thiên phú, Kho bảo vật, Hướng dẫn, Cài đặt và popup ngoài trận. UI trận đấu, logic, cân bằng, save và cheat giữ nguyên.

## v4.5.5 — Bộ bài chia đôi, đầu màn một hàng số liệu

- Màn Bộ bài chia đôi như ảnh mẫu: trái là bộ bài hiện tại 30 thẻ, phải là kho thẻ đã sở hữu chưa trong bộ; điện thoại dọc mỗi bên lưới đúng 3 lá một hàng, thẻ scale vừa nửa màn, hai cột cuộn độc lập.
- Mỗi thẻ có hình, tên, phí/độ hiếm/phe hoặc loại và nút − bỏ khỏi bộ / + thêm vào bộ nhỏ gọn cao 24px; thêm/bỏ cập nhật hai bên ngay, bộ đầy hoặc chạm giới hạn loại thì mở màn đổi thẻ, bộ chưa đủ 30 lá bấm Lưu báo rõ lý do.
- Kho có tìm kiếm, lọc loại thẻ/phe/độ hiếm và nút Đặt lại; đầu màn chỉ một hàng "Bộ bài 30/30 · Tướng X · Trang bị Y · Kế Z" cập nhật khi thêm/bỏ thẻ, không còn khối thống kê/đường cong phí; nút Đồ giám, Bài gợi ý, Hoàn tác và Lưu bộ bài giữ gọn. Chạm thẻ xem chi tiết/nâng nội tại như cũ.
- Giữ nguyên save, bộ bài cũ, cheat và logic trận.

## v4.5.2 — Màn chọn Chủ công hồ sơ mới

- Hồ sơ mới/chơi lại từ đầu vào thẳng màn Chọn Chủ công: lưới 4×2 đủ 8 Chủ công, chân dung lớn kèm tên, phe và nội tại, vừa trọn màn điện thoại không cuộn.
- Chạm Chủ công xem hồ sơ, nút Chọn/Chốt rõ ràng; chốt xong về màn chính v4.5.1 và nhận gói khởi đầu như cũ.
- Giữ nguyên logic trận, cân bằng, save cũ và cheat mở full tướng.

## v4.5.1 — Menu đầu game đơn giản, vào trận 2 chạm

- Màn chính: chân dung Chủ công lớn, tên/phe/nội tại, tiến trình gọn (cấp, ải hiện tại, số thẻ), hàng vòng tròn 8 Chủ công chạm để xem/chốt.
- Hàng nút dưới: Bộ bài · Đồ giám · Thiên phú · Khác (Kho bảo vật/Hướng dẫn/Cài đặt/Chơi lại) + nút lớn CHIẾN NGAY.
- CHIẾN NGAY mở màn chọn trận: Đánh ải hiện tại, Đấu tự do, Diễn võ, Bản đồ chương. Từ màn chính vào trận tối đa 2 chạm.
- Giữ nguyên logic trận, cân bằng, save cũ và cheat mở full tướng.

## v4.4.4 — Cân bằng trọn gói SR/SSR theo rà soát 28/12

- Hạ Triệu Vân (Máu 6→5, giáp chiêu 3→2) và Điển Vi (giáp chiêu 5→4).
- Nâng Cam Ninh (Công 3→4), Điêu Thuyền (sát thương chiêu chính 1→2), Lục Tốn (chiêu chính 2→3, tướng kề 1→2), Trương Phi (sát thương toàn quân địch 1→2) và Lỗ Túc (giáp toàn quân 1→2).
- Mô tả chiêu, dự báo và AI khớp số mới; không đổi độ hiếm, save hay cơ chế chiêu.

## v4.4.3 — Hạ cân bằng Triệu Nga, Nhạc Tiến, Trương Bào, Trương Hoành

- Triệu Nga và Nhạc Tiến (R giá 2): Máu 4→3, sát thương chiêu nền giảm 1 (Báo Cừu 4→3, Đăng Thành Tiên Phong 5→4), giữ bậc R và cơ chế chiêu độc quyền.
- Trương Bào Máu 4→3, Trương Hoành Máu 5→4.

## Cấu trúc thư mục
- `index.html` (`556.422 byte`, thuần code sạch, 0 Base64 ảnh/nhạc/font — ~154 KB sau gzip)
- `assets/img/` — 21 ảnh WebP (nền, 8 Chủ công, 8 atlas tướng, 3 khung bậc, mặt vá)
- `assets/vfx/` — 64 Sprite Sheet VFX 5-frame alpha + 12 flipbook 16-frame `hk_*.webp` (lazy-load theo chiêu thức)
- `assets/sfx/` — 59 file âm thanh MP3 thu âm thật (tải nền bằng `fetch` + `requestIdleCallback`)
- `assets/fonts/` — 3 font WOFF2 subset tiếng Việt (`Inter-400`, `Inter-700`, `Lora-700`)
- `AI_Handoff_Prompt.md` — Prompt chuẩn bàn giao cho mọi AI sửa tiếp chỉ cần gửi `index.html`

## Cách đưa lên GitHub Pages (1 phút)
1. Giải nén toàn bộ thư mục này vào gốc repository GitHub của bạn (đảm bảo `index.html` và thư mục `assets/` nằm cùng cấp).
2. `git add . && git commit -m "Deploy Ho Phu v4.1 GitHub Pages" && git push`
3. Trên GitHub: vào **Settings → Pages → Source: Deploy from a branch (`main` / `/root`) → Save**.
4. Chờ 30 giây mở link `https://<username>.github.io/<repo>/` trên PC hoặc iPhone SE 2!

> **Lưu ý:** Mã mở khóa 160 tướng (`DEV_CHEAT=true`) đang bật theo chốt của chủ dự án để kiểm tra; đổi thành `false` nếu muốn tắt.

## v4.4.2 — Cân bằng Nam Hoa Lão Tiên
- Nam Hoa Lão Tiên (N, giá 5): Thiên Thư gây 2 sát thương lên tướng địch đang ngửa và 1 lên tướng đang úp (trước 3/2), hồi chiêu 3 lượt giữ nguyên.

## v4.4.1 — Trình diễn thẻ địch rõ hình/tên
- Địch gắn trang bị: thẻ trang bị phóng lớn giữa màn kèm tên trang bị, tướng nhận và mô tả, giữ khoảng 1,15s (tăng tốc 1,05s, giảm chuyển động 0,95s) rồi mới nhập vào thẻ tướng địch; thẻ trang bị bay sau đó cũng lớn hơn, đọc được tên/mô tả, chữ nổi chỉ số tăng giữ nguyên.
- Địch úp mật kế: mặt úp phóng lớn kèm nhãn "Địch úp mật kế" giữ khoảng 1,35s (tăng tốc 1,2s, giảm chuyển động 1,05s), không lộ mặt kế.
- Địch lật/kích hoạt mật kế: hình thẻ kế phóng lớn giữa bàn kèm tên và mô tả đầy đủ, giữ khoảng 1,75s (tăng tốc 1,55s, giảm chuyển động 1,3s) rồi mới bùng hiệu ứng lên mục tiêu; sửa easing làm thẻ mờ sớm.
- Không đổi logic/cân bằng/save/UI phẳng; cheat giữ nguyên.

## v4.4.0 — Sửa P0+P1 theo báo cáo studio
- Cân bằng đầu game: gói khởi đầu 30 tướng N/R + 2 trang bị + **2 mật kế**, nhiều tướng R/giá cao hơn; Boss 1 bỏ SR địch và giảm máu Chủ công địch; Boss 8 hạ trần độ hiếm/máu/bậc nội tại địch, đường cong Boss san đều hơn. Chủ công yếu (Tư Mã Ý, Tào Tháo, Lưu Bị, Gia Cát Lượng) được buff nội tại/tuyệt kỹ, Chủ công mạnh (Tôn Sách, Đổng Trác, Tôn Quyền, Viên Thiệu) hạ nhẹ; khóa Chủ công giữ nguyên.
- Độ hiếm: SSR +1 máu nền, tướng R giá từ 2 +1 máu nền; bậc III phân tầng R +1 giáp, S +1 giáp +1 máu, SR +1 giáp +1 máu, SSR +2 giáp +2 máu.
- Gỡ chữ thương hiệu ngoài khỏi mọi bề mặt người chơi và mã nguồn hiển thị.
- Save sai trường được sửa từng trường (lọc id lạ/trùng, vá bộ bài, kẹp số) thay vì loại cả hồ sơ; trận đang dở hỏng thì bỏ trận, giữ tiến trình.
- VFX SR/SSR giảm lớp/kích thước/độ sáng flipbook, bỏ vẽ chồng lõi và vệt rift ở SR, thấy rõ thẻ và số sát thương.
- Audio: chuẩn hóa gain theo nhóm tiếng, thêm compressor/limiter cho SFX và nhạc nền, bỏ file ui quá ngắn khỏi vòng phát, chữ ghi đúng tiếng hiệu ứng ghi thật + nhạc nền tổng hợp.
- Farm đánh lại theo chương: thẻ ải thường 8%→26%, Boss 18%→36% từ chương 1 tới 10; bảo vật đánh lại tăng theo chương, Boss đánh lại cao hơn ải thường. Thưởng lần đầu 50%/Boss chắc chắn thẻ và Đấu tự do 40% giữ nguyên.
- Thuật ngữ thống nhất máu/thẻ/trang bị, gỡ chữ Anh lọt UI, sửa tên Trương Ngưng; badge số bài địch không đè tên Chủ công ở 375px, nút phụ tối thiểu 36px.
- Chiến dịch 60 ải (5+6+5+6+6+7+6+6+6+7), thiên phú 3 nhánh, Boss cuối 6 S/4 SR/4 SSR, SSR địch từ chương 4.

## v4.3.5 — Kết hợp trang bị xịn sò + thẻ kế hoành tráng
- Gắn trang bị: nền sân tối nhẹ tập trung, ấn chú/vòng sáng xoay dưới thẻ tướng nâng cao phóng lớn làm tâm, thẻ trang bị phát sáng mạnh bay vòng cung để lại vệt sáng dài mềm, hai thẻ khựng đối diện rồi trang bị hóa vệt sáng xoáy nhập vào — bùng sáng, tia kim loại, vòng xung kích, viền thẻ tướng sáng theo loại trang bị, đặt xuống có lực rung nhẹ; chỉ số nhảy + chữ nổi, tiếng gió/nâng trước, "keng" hùng hồn đúng mốc nhập, trầm đặt xuống sau. Tổng ~1,44s.
- Thẻ kế: úp kế thẻ bay vào ô có lực, ấn sáng lóe, bụi/vòng sáng dưới viền, nền tối nhẹ; lật kích hoạt làm tối nền, thẻ nâng ra giữa bàn phóng lớn xoay lật 3D, vệt sáng quét mặt bài, viền phát sáng theo loại kế, hào quang tia sáng + cột sáng quanh thẻ, bảng thông tin trượt vào sau khi ổn định, giữ đọc rồi thu về phía mục tiêu bùng hiệu ứng. Tiếng xếp lớp gió → giấy lật → chuông/phép → bùng kích hoạt; không lộ kế úp địch trước kích hoạt.
- Qua AnimationQueue khóa thao tác/try-finally mở khóa, particle tự dọn, giảm chuyển động thì gọn; không đổi logic/UI phẳng/save, bảo vật chương vẫn đã bỏ.

## v4.3.4 — Effect gắn trang bị đẹp hơn + tiếng keng
- Bỏ hẳn bảo vật chương: thắng ải không còn tự cấp 6 buff chương, không hiệu ứng trong trận và không hiển thị ở chiến dịch/thông tin trận/kết quả/Hướng dẫn; save cũ có dữ liệu bảo vật chương vẫn mở được và được dọn an toàn. Bảo vật nâng thẻ Khai Mạch Phù/Thông Linh Ấn/Thiên Mệnh Tỷ giữ nguyên.
- Làm lại effect gắn trang bị: thẻ tướng lấy đà nhẹ rồi nâng thẳng giữ vững làm tâm, thẻ trang bị bay vòng cung quanh thẻ để lại vệt sáng mềm tan dần, khựng trên đỉnh rồi nhập vào; đúng mốc nhập có chớp sáng gọn, tia lửa kim loại, hào quang theo loại trang bị và tiếng “keng” kim loại hùng hồn xếp lớp va chạm thật + trống trầm. Đặt xuống có lực kèm vòng sáng/bụi dưới chân thẻ; chỉ số lerp/chữ nổi giữ nguyên, qua AnimationQueue, giảm chuyển động thì gọn, không đổi logic/UI/save.

## v4.3.3 — Effect nhận trang bị mạnh hơn
- Gắn trang bị: thẻ tướng và thẻ trang bị cùng nâng cao khỏi ô, xoáy quanh nhau một vòng thu hẹp dần rồi nhập vào; hào quang/vệt sáng theo loại trang bị mạnh hơn, đặt xuống có lực kèm vòng sáng/bụi nhỏ dưới chân thẻ và rung bàn nhẹ. Chỉ số vẫn nhảy dần (lerp) + chữ nổi phần tăng; qua AnimationQueue, giảm chuyển động thì gọn, không đổi logic/UI/save.

## v4.3.2 — Effect gắn trang bị + nâng cấp mưu kế
- Gắn trang bị: thẻ tướng nâng lên khỏi ô, thẻ trang bị phát sáng theo loại (Vũ khí/Giáp/Ngựa/Ngọc) bay tới nhập vào thẻ tướng, hào quang quanh thẻ, đặt xuống lại; số Công/Máu nhảy dần và chữ nổi +Công/+Máu/+Giáp hiện rõ. Qua AnimationQueue, khóa thao tác, try/finally mở khóa; giảm chuyển động thì gọn.
- Mưu kế: úp xuống có lực nhẹ, bụi nhỏ dưới viền dưới thẻ và tiếng rõ; lật kích hoạt thẻ nâng từ ô kế lên giữa bàn vừa nhấc vừa xoay lật, viền sáng theo loại kế, vệt sáng quét mặt bài, bảng thông tin ngắn hiện sau khi thẻ ổn định, giữ đọc rồi thu về phía mục tiêu; tiếng xếp lớp từng nhịp. Không lộ kế úp địch, không đổi logic kích hoạt.
- Bàn đấu giữ phẳng (không nghiêng 2.5D), core logic/UI trận đấu/save giữ nguyên.

## v4.3.1 — Giai đoạn 1 VFX
- Tách tầng VFX: `AnimationQueue` (async/await, khóa click/touch bàn đấu khi diễn hoạt, try/finally mở khóa), `VFXCanvas` (Canvas 2D `lighter`, tự dọn particle), `SFXEngine` (khung dùng tiếng thật hiện có). Core logic giữ nguyên 100%.
- Bàn đấu nghiêng 2.5D đã bỏ theo chốt test điện thoại; bàn đấu, bài trên tay, HUD, nút bấm, popup/tấm chi tiết đều phẳng 2D.
- Đặt bài Summon Slam: bay lên `scale(1.35)` → khựng 60ms trên ô đích → đập xuống `scale(1)` trong 120ms ease-in; chạm bàn shockwave + 16 hạt khói quanh chân thẻ + rung khung bàn ±4px/150ms. Tướng úp/mật kế úp hiệu ứng nhỏ gọn quanh thẻ, không lộ độ hiếm.
- Chưa làm Giai đoạn 2 (lật bài 3D Focus Reveal) và Giai đoạn 3 (Clash/Cut-in/SFX mới) — chờ test ổn trên điện thoại.

## v4.1
- SR/SSR Entrance: tướng SR/SSR xuất trận có cut-in riêng, hiệu ứng hạ sân theo bậc.

## v4.2.7
- Màn kết quả báo rõ phần thưởng: hình + tên + độ hiếm thẻ nhận được, hoặc không nhận thẻ lần này kèm tỷ lệ; kèm bảo vật/EXP. Sau ải có nút Đánh ải tiếp theo / Về Chiến dịch / Chuẩn bị bộ bài riêng / Về sảnh, không tự đẩy vào chuẩn bị thẻ.

## v4.2.6
- Sửa mất hình thẻ mật kế (và trang bị): hình thẻ plate vẽ bằng URL trực tiếp + background đầy đủ trong inline style (không qua biến CSS/shorthand), bỏ z-index âm của lớp hình thẻ, preload 3 plate khi mở game/vào trận; màn thưởng hiện hình thẻ mới nhận. Mặt úp vẫn giữ bí mật.

## v4.2.5
- Sửa kẹt tấm chi tiết tướng khi dùng chiêu tự buff/toàn quân (và úp mật kế từ bảng lệnh): tấm/bảng lệnh thu xuống trước khi hiệu ứng chiêu chạy, không che sân, ra chiêu xong bấm tiếp bình thường.

## v4.2.4
- Cân lại bộ bài địch chiến dịch theo chương: ải 1-1 địch toàn N/R, chương 1 tối đa 1–2 S (Boss 1 SR), SR từ chương 3, SSR từ Boss chương 3; độ hiếm địch tăng dần tới chương 10 (Boss cuối 6 S/4 SR/4 SSR). Đấu tự do/Diễn võ giữ nguyên.
- Sửa nền đen khung vuông ở VFX skill SR/SSR: 12 flipbook `hk_*` nền đen đặc được khử đen thành alpha thật khi tải (alpha theo độ sáng, màu khử nhân), không còn lộ khung đen trên sân; bỏ cắt ellipse cứng ở sprite sheet chiêu độc quyền để hào quang tan mềm.
- Thưởng chiến dịch lần đầu: ải thường 50% thẻ mới, Boss chắc chắn 1 thẻ; Đấu tự do 40%, đánh lại 15%/Boss 25%.
- Trả UI trận đấu về bản v4.1 (tấm thông tin trượt từ đáy, không Quick Bar / tấm chi tiết 2 tab / chip phụ).
- Giữ cân bằng mật kế: Chông Sắt giảm 3 + phản 2, Lôi Đình giật 3 + tăng hồi chiêu (Chủ công +1 giáp), Đoạt Phù địch hết phù thì Chủ công +2 giáp, Thủy Công phá tối đa 3 giáp, Phục Binh bỏ gây cháy.
- Giữ buff trang bị: Đồng Lân Giáp gắn nhận 3 giáp; Long Đảm Thương/Hổ Phách gắn +1 giáp; Lãnh Nguyệt/Thanh Thông/Phi Sương tăng giáp khi gắn; Hắc Diệu +2 Công khi Chủ công còn tối đa nửa máu.
