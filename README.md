# Interactive Confession Page

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

Trang web tĩnh tương tác vui nhộn (HTML, CSS, JavaScript thuần) với hiệu ứng nền gradient chuyển động, các nút bấm tương tác thay đổi vị trí theo lựa chọn của người xem và phát âm thanh đi kèm.

## Tính năng chính
- **Giao diện tĩnh gọn nhẹ:** Không cần framework hay bước build, chạy trực tiếp bằng trình duyệt.
- **Nền gradient động & responsive:** Sử dụng CSS `@keyframes` và `@media screen and (max-width: 550px)` để thích ứng trên màn hình nhỏ.
- **Tương tác nhiều bước:** Gồm màn hình mở đầu, biểu mẫu câu hỏi tương tác (`#form1`) với các nút bấm thay đổi/ẩn hiện qua các hàm `hide*()`, `troll*()`, `inrel()`, `inrel2()`, và màn hình kết thúc (`#yess`).
- **Tích hợp âm thanh:** Phát 3 tệp âm thanh/media đặt trong `nhdinh_thathinh/audio/` theo từng thao tác bấm nút.

## Cấu trúc thư mục

```text
interactive-confession-page/
├── README.md
└── nhdinh_thathinh/
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   └── script.js
    └── audio/
        ├── Download (1).mp4    (~24 KB — hiệu ứng ngắn khi bấm nút từ chối)
        ├── Download (2).mp4    (~3.7 MB — âm thanh nền bước câu hỏi)
        └── videoplayback.mp4   (~3.8 MB — âm thanh màn hình kết thúc)
```

## Xem trước cục bộ (Local Preview)

```bash
git clone https://github.com/nhdinhdev03/interactive-confession-page.git
cd interactive-confession-page/nhdinh_thathinh
```

Sau đó chọn một trong các cách sau:
- **Cách 1 — Mở trực tiếp:** Mở file `nhdinh_thathinh/index.html` bằng trình duyệt web bất kỳ.
- **Cách 2 — Chạy HTTP server cục bộ (khuyến nghị):**
  ```bash
  python3 -m http.server 8000
  ```
  Rồi truy cập `http://localhost:8000` (hoặc dùng extension **Live Server** trong VS Code).

## Tùy chỉnh nội dung & âm thanh

- **Chỉnh sửa câu chữ và tiêu đề:** Cập nhật nội dung trong `nhdinh_thathinh/index.html` (các thẻ `<h1>`, `<h2>`, `<p>`, `<button>`) và các chuỗi thay đổi động trong `nhdinh_thathinh/js/script.js` (`inrel()`, `troll()`, `trollalt()`).
- **Thay đổi âm thanh:** Thay thế các file trong `nhdinh_thathinh/audio/` hoặc sửa thuộc tính `src` của 3 thẻ `<audio>`:
  - `#audio2`: mặc định `audio/Download (1).mp4` (khi bấm các nút từ chối).
  - `#audio3`: mặc định `audio/Download (2).mp4` (khi chuyển sang bước câu hỏi trong `inrel()`).
  - `#audio`: mặc định `audio/videoplayback.mp4` (khi xác nhận ở bước cuối trong `inrel2()`).
- **Chỉnh giao diện & màu nền:** Tùy biến CSS trong `nhdinh_thathinh/css/style.css` (màu gradient ở `body`, cỡ chữ, font chữ `Be Vietnam` và `Amatic SC` tải từ Google Fonts).

## Ghi chú
- Một số thẻ `<link rel="icon">` / `apple-touch-icon` trỏ tới thư mục `image/` và `/manifest.json` hiện không có sẵn trong repo; điều này không ảnh hưởng đến luồng tương tác chính của trang.
- Các tệp media trong `audio/` có định dạng `.mp4` và được phát thông qua thẻ `<audio>` khi người dùng tương tác (tuân theo chính sách phát media của trình duyệt hiện đại).

## Tác giả
**Nguyễn Hoàng Dinh** — [@nhdinhdev03](https://github.com/nhdinhdev03)