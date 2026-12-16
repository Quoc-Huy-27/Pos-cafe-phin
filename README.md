# POS Cà phê phin

Ứng dụng bán hàng cho quán cà phê/trà take away: chọn món, in bill (khổ 58mm), lưu lịch sử, kho nguyên liệu có cảnh báo, chi phí & mục tiêu doanh thu, chiến dịch khuyến mãi, thống kê theo ngày/tuần/tháng/chu kỳ.
Chạy hoàn toàn trên trình duyệt (một file `index.html`), không cần server hay cơ sở dữ liệu.

## Đưa lên GitHub Pages (không cần dùng lệnh)

1. Đăng nhập GitHub → **New repository** → đặt tên (ví dụ `pos-cafe`) → **Public** → Create.
2. Trong repo vừa tạo bấm **Add file → Upload files**, kéo thả **tất cả file** trong thư mục này (kể cả `.nojekyll`) → **Commit changes**.
3. Vào **Settings → Pages** → mục *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, thư mục **/ (root)** → **Save**.
4. Chờ 1–2 phút, GitHub hiện địa chỉ dạng `https://<tên-tài-khoản>.github.io/pos-cafe/`. Mở bằng điện thoại/máy tính là dùng được.

### Hoặc dùng lệnh
```bash
git init && git add . && git commit -m "POS cafe"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/pos-cafe.git
git push -u origin main
```
Sau đó làm bước 3 ở trên.

## Cài như một ứng dụng
- **Android/Chrome:** menu ⋮ → *Cài đặt ứng dụng* (Add to Home screen).
- **iPhone/Safari:** nút Chia sẻ → *Thêm vào MH chính*.
- **Máy tính (Chrome/Edge):** biểu tượng cài đặt ở thanh địa chỉ.
Sau lần mở đầu tiên app dùng được cả khi mất mạng.

## In bill
Bấm **Lưu & in bill** → hộp thoại in của trình duyệt mở ra. Chọn máy in nhiệt K58/K80, lề *None/Không*, bỏ chọn *Headers and footers*. Khổ giấy cuộn hãy đặt trong thiết lập máy in.

## Dữ liệu lưu ở đâu?
- Đơn hàng, kho, công thức, chi phí, chiến dịch lưu trong **trình duyệt của từng thiết bị** (localStorage) theo từng địa chỉ web. Không có dữ liệu nào nằm trong repo GitHub.
- Điện thoại và máy tính là hai sổ riêng. Hãy dùng **Lịch Sử → Sao lưu** (file .json) mỗi cuối ngày và **Khôi phục** khi đổi máy hoặc xóa dữ liệu trình duyệt. Có thể xuất CSV để mở bằng Excel.
- Repo để **Public** thì ai có link cũng mở được giao diện app, nhưng không thấy dữ liệu bán hàng của bạn (dữ liệu nằm trên máy bạn).

## Cập nhật phiên bản
Thay `index.html` bằng bản mới trong repo, và đổi `pos-cafe-v1` thành `pos-cafe-v2` trong `sw.js` để thiết bị đã cài lấy bản mới.

## Các file
| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ ứng dụng |
| `manifest.webmanifest`, `icon*.png/svg` | Cài như app, logo |
| `sw.js` | Chạy offline |
| `.nojekyll` | Báo GitHub Pages không xử lý Jekyll |
