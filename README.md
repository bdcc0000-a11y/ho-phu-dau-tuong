# Hổ Phù · Đấu Tướng Tam Quốc (v4.0.3 — GitHub Pages Edition)

## Cấu trúc thư mục
- `index.html` (`~444 KB`, thuần code sạch, 0 Base64 ảnh/nhạc/font — ~115 KB sau gzip)
- `assets/img/` — 21 ảnh WebP (nền, 8 Chủ công, 8 atlas tướng, 3 khung bậc, mặt vá)
- `assets/vfx/` — 64 Sprite Sheet VFX 5-frame alpha (lazy-load theo chiêu thức)
- `assets/sfx/` — 59 file âm thanh MP3 thu âm thật (tải nền bằng `fetch` + `requestIdleCallback`)
- `assets/fonts/` — 3 font WOFF2 subset tiếng Việt (`Inter-400`, `Inter-700`, `Lora-700`)
- `AI_Handoff_Prompt.md` — Prompt chuẩn bàn giao cho mọi AI sửa tiếp chỉ cần gửi `index.html`

## Cách đưa lên GitHub Pages (1 phút)
1. Giải nén toàn bộ thư mục này vào gốc repository GitHub của bạn (đảm bảo `index.html` và thư mục `assets/` nằm cùng cấp).
2. `git add . && git commit -m "Deploy Ho Phu v4.0.3 GitHub Pages" && git push`
3. Trên GitHub: vào **Settings → Pages → Source: Deploy from a branch (`main` / `/root`) → Save**.
4. Chờ 30 giây mở link `https://<username>.github.io/<repo>/` trên PC hoặc iPhone SE 2!

> **Lưu ý phát hành:** Mở `index.html` tìm `const DEV_CHEAT=true;` và đổi thành `false` nếu muốn tắt mã mở khóa 160 tướng trước khi phát hành công khai.

## v4.0.3
- SR/SSR Entrance: tướng SR/SSR xuất trận có cut-in riêng, hiệu ứng hạ sân theo bậc.
