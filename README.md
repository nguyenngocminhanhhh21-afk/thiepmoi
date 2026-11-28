# Dear, my friend

Thiệp sinh nhật dạng phong bì: chạm vào phong bì để mở, chạm vào tấm thiệp để rút ra full khổ (kèm mã QR quét được bằng Camera hoặc Zalo).

Trang chỉ gồm HTML, CSS và một đoạn JavaScript thuần. Không cần build, không cần cài thư viện.

## Cách hoạt động

1. **Phong bì đóng** (`img/closed.jpg`). Chạm vào để mở.
2. **Phong bì mở** (`img/open.jpg`). Ảnh thiệp đã được lồng vào tờ giấy trắng, hai cánh phong bì phía trước vẫn che lên trên.
3. **Thiệp đầy đủ** (`img/card.png`). Chạm vào thiệp, thiệp trượt ra và phóng to. Bấm "Cất thiệp lại", bấm ra ngoài hoặc nhấn `Esc` để cất.

Có hỗ trợ bàn phím (`Tab`, `Enter`, `Esc`), điện thoại có tai thỏ, và tắt hiệu ứng khi hệ thống bật "giảm chuyển động".

## Cấu trúc

```
index.html                       trang thiệp
img/closed.jpg                   phong bì đóng
img/open.jpg                     phong bì mở, đã lồng thiệp vào
img/card.png                     thiệp đầy đủ (giữ độ phân giải cao để quét QR)
source/envelope-open-empty.png   ảnh phong bì mở gốc, tờ giấy còn trống
tools/make_open_image.py         script lồng thiệp vào tờ giấy
```

## Chạy thử trên máy

Mở thẳng `index.html` bằng trình duyệt, hoặc chạy một server tĩnh:

```bash
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

## Đưa lên GitHub Pages

1. Tạo repo mới trên GitHub, đẩy toàn bộ thư mục này lên nhánh `main`.
2. Vào **Settings → Pages**.
3. Ở **Build and deployment**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi **Save**.
4. Sau khoảng một phút, thiệp có địa chỉ dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

## Đổi thiệp hoặc ảnh

- **Đổi thiệp bên trong:** thay `img/card.png` bằng thiệp mới (tỉ lệ 3:4), rồi chạy lại script để cập nhật phong bì mở:

  ```bash
  pip install pillow numpy
  python tools/make_open_image.py
  ```

  Tuỳ chọn: `--margin 0` để thiệp phủ kín tờ giấy, `--out` để đổi nơi lưu. Xem `python tools/make_open_image.py --help`.
- **Đổi phong bì:** thay `img/closed.jpg` và `source/envelope-open-empty.png`. Nếu tờ giấy trắng ở vị trí khác, truyền khung mới qua `--paper X0 X1 Y0` (toạ độ điểm ảnh, `Y0` là mép trên của tờ giấy).
- **Đổi chữ và màu:** sửa trực tiếp trong `index.html`. Màu nằm ở khối `:root` đầu phần `<style>`, chữ hướng dẫn nằm trong thẻ `<p class="hint ...">`.

## Lưu ý

- Mã QR trong `img/card.png` là ảnh tĩnh, trang không đọc hay thay đổi nội dung mã.
- Repo public thì ai có link cũng mở được thiệp. Nếu chỉ muốn gửi riêng, dùng repo private (GitHub Pages cho repo private cần gói trả phí) hoặc đừng chia sẻ địa chỉ trang.
- Kiểm tra quyền sử dụng của ảnh nền (phố, cây) và hai con tem trong ảnh phong bì trước khi công khai.
- Font Quicksand tải từ Google Fonts. Khi không có mạng, trang tự dùng font hệ thống.
