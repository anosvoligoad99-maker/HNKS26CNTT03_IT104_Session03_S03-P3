| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | điền sau khi xem F12 Accessibility | điền kết quả W3C | so ảnh 390px |
| B | 5 (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | điền sau khi xem F12 Accessibility | điền kết quả W3C | Gốc để so |
| C | Ít hơn bản B do `<aside>` nằm trong `<article>` và `<footer>` nằm trong `<main>` | điền sau khi xem F12 Accessibility | điền kết quả W3C | so ảnh 390px |

Ở bản B, các thẻ `<header>`, `<main>`, `<aside>`, `<footer>` đều nằm trực tiếp dưới `<body>` nên được nhận diện đầy đủ là các vùng mốc cấp trang. Ở bản C, thẻ `<aside>` bị đặt lồng bên trong `<article>` và thẻ `<footer>` bị đặt lồng bên trong `<main>`, khiến chúng mất vai trò vùng mốc cấp trang như ở bản B.
Trình kiểm của W3C chỉ kiểm tra tính hợp lệ về mặt cú pháp HTML (thẻ đóng/mở, thuộc tính, cấu trúc lồng thẻ được phép theo đặc tả HTML), chứ không đánh giá cấu trúc ngữ nghĩa vùng trợ năng hay trải nghiệm của người dùng.
**Bản giữ lại:** Chọn **bản B** (`ban-b.html`), vì cấu trúc các thẻ ngữ nghĩa đặt đúng cấp bậc dưới `<body>`, tạo đầy đủ và rõ ràng các vùng trong cây trợ năng cho trình đọc màn hình.
**Sửa bản C (`ban-c-da-sua.html`):** Giữ nguyên toàn bộ nội dung chữ, chỉ di chuyển thẻ `<aside>` ra ngoài `<article>` và `<main>`, đồng thời chuyển thẻ `<footer>` ra ngoài `<main>` để nằm ngang hàng với `<main>` bên trong `<body>`.