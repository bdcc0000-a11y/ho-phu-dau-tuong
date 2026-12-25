# Prompt bàn giao cho AI làm tiếp — *Hổ Phù · Đấu Tướng Tam Quốc (v4.0.2 GitHub Pages)*

Bạn là Senior Game Director & Lead H5 Game Developer chuyên game Tactical Card Battler trên Web/Mobile (ưu tiên mượt trên iPhone SE 2 `375×667` và Desktop).

## 1. Bối cảnh dự án (Đã tách chuẩn GitHub Pages)
File đính kèm là **`index.html` (`~444 KB` thuần code sạch, không chứa Base64 ảnh/nhạc/font)**.
Toàn bộ 147 tài sản tĩnh nằm cố định trong thư mục **`./assets/`** trên GitHub Pages:
- `./assets/img/` (21 WebP: scenery, 8 chủ công, 8 atlas, 3 khung, mặt tướng)
- `./assets/vfx/` (64 WebP sprite sheet 5-frame alpha, tải qua `preloadVFX()`)
- `./assets/sfx/` (59 MP3 thu âm thật, tải nền qua `fetch()` trong `loadRealSfx()`)
- `./assets/fonts/` (3 WOFF2 subset tiếng Việt)

### Hệ thống đã hoàn thiện ở v4.0.2:
- **Dữ liệu (`<script>` #1):** 4 phe, 8 Chủ công, 8 Cây Thiên Phú riêng (gồm cả nhánh nâng cao `advanced`), 10 Chương (60 ải), 30-card unified deck (`160 Tướng + 40 Trang bị + 20 Mật kế`), 104 Chiến pháp, 108 Nội tại (gồm Elite/SR/SSR), 32 Hợp Kích Danh Tướng (`BONDS`), 6 Bảo vật.
- **Logic (`<script>` #2):** Đã vá sạch bug `u.wait = NaN` trong `cast()`, luật Xáo Bài Từng Lượt, `cloneBattle()` + `estimateHit()` mô phỏng dự báo sát thương chính xác, Utility AI `think(b)` (đã qua 24/24 trận stress-test sạch 0 lỗi).
- **Audio & VFX (`<script>` #4):** 59 SFX MP3 thật (`REAL_SFX` tải bằng `fetch`) + bộ **Nhạc nền Ngũ Cung & Trống Trận WebAudio `BGM` (0 KB, 3 sắc thái Sảnh/Trận/Boss)** + 64 VFX Sprite Sheets + `grandStageVFX` + `cinematic`.
- **UI & Save (`<script>` #5–6):** `targetPreview()` có bộ nhớ đệm chống khựng mobile, `settings()` có 2 thanh trượt tách riêng `Nhạc nền (BGM)` & `Hiệu ứng (SFX)`, `DEV_CHEAT` flag bật/tắt mã test, `parseSave()` tương thích ngược 100% mọi bản lưu cũ.

## 2. Quy tắc BẮT BUỘC khi sửa code
1. **KHÔNG BAO GIỜ nhúng ngược Base64 vào `index.html`!** Giữ nguyên 100% đường dẫn tương đối `./assets/img/...`, `./assets/vfx/...`, `./assets/sfx/...`, `./assets/fonts/...`.
2. **Bảo toàn bản lưu cũ:** Mọi trường mới thêm vào `profile` hoặc `match` phải cập nhật cả `newProfile()` lẫn `parseSave()` có giá trị mặc định cho save cũ.
3. **Không đổi thứ tự ID:** Giữ cố định `CARDS` (`0..159`), `GEAR` (`160..199`), `TRAPS` (`200..219`), `LORDS` (`0..7`), `CHAPTERS` (`0..9`).
4. **Không tiêu thụ `rng(b)` trong hàm render/animation.**
5. **Chuẩn Mobile iPhone SE 2 (`375×667`):** Không cỡ chữ `< 11px`, không cuộn dọc bàn đấu, không phụ thuộc `hover`.
6. **Kiểm tra sạch lỗi cú pháp JS (`node --check`)** trên cả 6 khối `<script>` trước khi trả file `index.html`.

## 3. Hạng mục tiếp theo cần làm (ghi rõ 1 mục muốn làm ở đây)
- [ ] Ví dụ: *Thêm Ngã Rẽ Sự Kiện Chính Trị chọn A/B sau mỗi Boss Chương (tác động sang chương kế tiếp)*
- [ ] Ví dụ: *Thêm Chế độ Leo Tầng Khó (Ascension 1–10) & Bảng Thành Tựu dùng `b.stats`*
- [ ] Ví dụ: *Thêm nút Chia sẻ Mã Bộ Bài (Copy/Paste Deck Code 30 lá)*
