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

## Dùng nhiều thiết bị chung một sổ (đồng bộ qua GitHub)
Dữ liệu bán hàng nằm trong **một repo riêng tư khác** (không phải repo chứa app), để người ngoài không xem được.
1. Tạo repo mới, đặt **Private**, ví dụ `pos-cafe-data` (có thể để trống).
2. GitHub → Settings → Developer settings → **Fine-grained personal access tokens** → *Generate new token*: chọn **Only select repositories** = repo dữ liệu; quyền **Contents: Read and write**; đặt hạn dùng (ví dụ 1 năm). Sao chép token.
3. Trên **mỗi thiết bị** mở app (bản GitHub Pages) → **Cài Đặt → Đồng bộ GitHub**: nhập `tên-tài-khoản/pos-cafe-data`, nhánh `main`, dán token → *Lưu & kết nối*.
4. Thiết bị đầu tiên đẩy dữ liệu lên. Các thiết bị sau **kết nối trước khi sửa Cài Đặt** để nhận dữ liệu và cài đặt chung.
- App tự đồng bộ mỗi 30 giây và ngay sau mỗi thay đổi. Đơn hàng được gộp từ mọi máy, mã đơn có chữ cái riêng của từng máy (ví dụ `HD1812-A001`, `HD1812-B001`) nên không trùng.
- Tồn kho tính từ nhật ký nhập/kiểm kho + đơn bán của mọi máy nên các máy luôn khớp nhau. Cài đặt (giá, công thức, topping, chiến dịch…) lấy theo lần sửa gần nhất.
- Token chỉ lưu trên từng thiết bị, không nằm trong dữ liệu đồng bộ. Mất máy thì thu hồi token trên GitHub.
- Dữ liệu nằm ở thư mục `pos/` của repo dữ liệu: `settings.json` và `o-YYYY-MM.json` (đơn theo tháng).
- Bản chạy trên trang Claude không cho gọi GitHub, hãy dùng bản GitHub Pages.

## Mã QR trên bill
Cài Đặt → **Mã QR in cuối bill**: tải ảnh QR (ngân hàng/Zalo/fanpage) và nhập dòng chữ bên dưới. Ảnh in ở cuối mỗi bill.

## Dữ liệu lưu ở đâu?
- Đơn hàng, kho, công thức, chi phí, chiến dịch lưu trong **trình duyệt của từng thiết bị** (localStorage) theo từng địa chỉ web. Không có dữ liệu nào nằm trong repo GitHub.
- Điện thoại và máy tính là hai sổ riêng. Hãy dùng **Lịch Sử → Sao lưu** (file .json) mỗi cuối ngày và **Khôi phục** khi đổi máy hoặc xóa dữ liệu trình duyệt. Có thể xuất CSV để mở bằng Excel.
- Repo để **Public** thì ai có link cũng mở được giao diện app, nhưng không thấy dữ liệu bán hàng của bạn (dữ liệu nằm trên máy bạn).

## Cập nhật phiên bản
Thay `index.html` bằng bản mới trong repo, và tăng số trong `pos-cafe-v3` (ví dụ `pos-cafe-v4`) trong `sw.js` để thiết bị đã cài lấy bản mới.

## Các file
| File | Vai trò |
|---|---|
| `index.html` | Toàn bộ ứng dụng |
| `manifest.webmanifest`, `icon*.png/svg` | Cài như app, logo |
| `sw.js` | Chạy offline |
| `.nojekyll` | Báo GitHub Pages không xử lý Jekyll |
