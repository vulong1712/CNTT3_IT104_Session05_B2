# P3. Bốn cách nhúng phông
## 1. Dự đoán trước khi mở trang

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông dự đoán | CSS của Google tải trước hay sau `style.css` |
|---|---|---:|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng (synthesized) | 2 họ phông (có thể tải 6 tệp theo tập ký tự) | Trước `style.css`, vì thẻ Google Fonts đứng trước thẻ liên kết `style.css` |
| `ban-import` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng (synthesized) | 2 họ phông (có thể tải 6 tệp theo tập ký tự) | Sau khi `style.css` bắt đầu/tải xong, vì `@import` nằm trong `style.css` |
| `ban-import-sau` | Merriweather/Georgia dự phòng / Source Sans 3/Arial dự phòng / Arial nghiêng dự phòng |  tải 2 tệp |  Google CSS tải sau `style.css` |
| `ban-moi-kieu` | Merriweather/Georgia dự phòng / Source Sans 3/Arial dự phòng / Arial nghiêng dự phòng | tải nhiều tệp (khoảng 10+ tệp vì URL xin nhiều độ đậm) | Google CSS tải trước `style.css`. |

## 2. Kết quả đo bằng Network và Rendered Fonts

| Bản | Phông thực tế của `h1` / đoạn văn / câu thơ | Số tệp phông tải | Thứ tự/khung thời gian |
|---|---|---:|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng | 6 tệp `.woff2` trong hai lần đo | Google Fonts CSS xuất hiện trước `style.css` |
| `ban-import` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng | 6 tệp `.woff2` trong hai lần đo | `style.css` được yêu cầu trước, Google Fonts CSS bắt đầu sau nó |
| `ban-import-sau` | Georgia / Arial / Arial nghiêng | 0 tệp phông |  Không tải CSS của Google |
| `ban-moi-kieu` | Georgia / Arial / Arial nghiêng |  9 tệp (~382 KB) |  Tải trước / song song với `style.css` |

Hai lần đo của từng bản cho kết quả tương tự.

## 3. Giải thích chỗ dự đoán lệch số đo

- Dự đoán ban đầu lấy số họ phông theo tên Merriweather và Source Sans 3, nhưng Network đếm **tệp `.woff2` theo tập ký tự**, nên mỗi họ phông có thể tạo ra nhiều tệp. Đo thực tế: `ban-link` và `ban-import` mỗi lần tải 6 tệp `.woff2`.
- Trong `ban-import-sau`, `@import` đứng sau `body { ... }`, nên theo quy tắc CSS nó là vị trí không hợp lệ. Trình duyệt không tạo CSSRule `@import` và không tải Google Fonts.
- Trong `ban-moi-kieu`, tải 9 tệp thay vì tất cả độ đậm: Trình duyệt chỉ tải phần thực sự dùng trên trang (3 tệp Merriweather 700 + 3 tệp Source Sans 3 thường + 3 tệp Source Sans 3 nghiêng thật cho `blockquote`), nhưng vì là variable font nên dung lượng nặng tới ~382 KB.
- Câu thơ trong `blockquote` là nghiêng bằng `font-style: italic`. Khi không có tệp chữ nghiêng riêng (ví dụ `ban-link` chỉ yêu cầu Merriweather 700 và Source Sans 400), trình duyệt có thể dùng **synthesized italic** từ mặt chữ thường.

Thông báo sao chép từ trình kiểm CSS/CSS language service cho `ban-import-sau/css/style.css`:

```text
The @import rule must precede all other valid at-rules and style rules in a stylesheet (ignoring @charset and @layer).
```

Trong DevTools, kiểm tra xác nhận thêm: `CSSStyleSheet.cssRules` không chứa `CSSRule.IMPORT_RULE` và giá trị `imports = 0`.

## 4. Chọn bản cho câu lạc bộ

Chọn `ban-link` vì 2 lý do dựa trên số đo:
1. Nhẹ và ít tệp hơn: Chỉ tải 6 tệp (~153 KB) so với 9 tệp (~382 KB) của `ban-moi-kieu` (nhẹ hơn ~2,5 lần), giúp người dùng 3G ở quê tải nhanh và tiết kiệm dung lượng.
2. Không bị trễ nối tiếp: Nhờ dùng `<link>` (kèm `preconnect`), Google CSS tải song song ngay cùng `style.css`, không phải chờ `style.css` tải xong mới gọi như `ban-import` (và không bị lỗi mất phông như `ban-import-sau`).
