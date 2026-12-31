# Kho Game Registry (GitHub OTA)

Thư mục này chứa danh mục game (`catalog.json`) và các gói nén `.zip` (`packages/`) để ứng dụng iOS **Kho Game** (`com.finn.mary`) tự kiểm tra và tải game mới / bản cập nhật về máy mà **không cần đóng gói hay ký lại `.ipa`**.

## Cách xuất bản game mới hoặc bản cập nhật lên GitHub

1. Cập nhật số phiên bản (`version`) và `changelog` trong `public/game.manifest.json` của game.
2. Chạy lệnh đóng gói (điền đúng `username/repo` GitHub của bạn):
   ```bash
   npm run build
   node scripts/pack-game.mjs --dist dist --repo <github-user>/<repo-name>
   ```
   Script sẽ tự động:
   - Nén toàn bộ `dist/` thành `registry/packages/<game-id>-v<version>.zip`
   - Tính mã băm `SHA-256` & dung lượng byte chính xác
   - Cập nhật `registry/catalog.json`
3. Đẩy thư mục `registry/` lên nhánh `main` của repo GitHub (public):
   - Link `catalog.json` dùng trong app sẽ có dạng:
     `https://raw.githubusercontent.com/<github-user>/<repo-name>/main/registry/catalog.json`
4. Mở **Kho Game** trên iPhone → nhấn nút làm mới `↻` → app tự nhận bản mới và cho tải về!
