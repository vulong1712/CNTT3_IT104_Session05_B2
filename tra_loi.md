# P3. Bốn cách nhúng phông

## Môi trường đo

- Thử nghiệm bằng trình duyệt Chrome/Chromium, đã tắt bộ nhớ đệm.
- Giả lập mạng **Slow 3G / 3G** (độ trễ khoảng 400 ms) ở thẻ Network.
- Mỗi bản được tải lại và đo 2 lần; không ghi mili giây cụ thể, chỉ ghi thứ tự.

## 1. Dự đoán trước khi mở trang

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông dự đoán | CSS của Google tải trước hay sau `style.css` |
|---|---|---:|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng (synthesized) | 2 họ phông (có thể tải 6 tệp theo tập ký tự) | Trước `style.css`, vì thẻ Google Fonts đứng trước thẻ liên kết `style.css` |
| `ban-import` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng (synthesized) | 2 họ phông (có thể tải 6 tệp theo tập ký tự) | Sau khi `style.css` bắt đầu/tải xong, vì `@import` nằm trong `style.css` |
| `ban-import-sau` | Merriweather/Georgia dự phòng / Source Sans 3/Arial dự phòng / Arial nghiêng dự phòng | 0; `@import` đặt sai vị trí nên có thể bị bỏ qua | Không tải được, vì `@import` đặt sau một quy tắc CSS |
| `ban-moi-kieu` | Merriweather/Georgia dự phòng / Source Sans 3/Arial dự phòng / Arial nghiêng dự phòng | 0; không có liên kết Google Fonts và không có `@import` | Không có CSS Google Fonts |

## 2. Kết quả đo bằng Network và Rendered Fonts

| Bản | Phông thực tế của `h1` / đoạn văn / câu thơ | Số tệp phông tải | Thứ tự/khung thời gian |
|---|---|---:|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng | 6 tệp `.woff2` trong hai lần đo | Google Fonts CSS xuất hiện trước `style.css` |
| `ban-import` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 nghiêng | 6 tệp `.woff2` trong hai lần đo | `style.css` được yêu cầu trước, Google Fonts CSS bắt đầu sau nó |
| `ban-import-sau` | Georgia / Arial / Arial nghiêng | 0 tệp phông | Không có yêu cầu tới Google Fonts; CSS Google không xuất hiện trong Network |
| `ban-moi-kieu` | Georgia / Arial / Arial nghiêng | 0 tệp phông | Chỉ tải `style.css` địa phương; không có yêu cầu CSS Google Fonts |

Hai lần đo của từng bản cho kết quả tương tự.

## 3. Giải thích chỗ dự đoán lệch số đo

- Dự đoán ban đầu lấy số họ phông theo tên Merriweather và Source Sans 3, nhưng Network đếm **tệp `.woff2` theo tập ký tự**, nên mỗi họ phông có thể tạo ra nhiều tệp. Đo thực tế: `ban-link` và `ban-import` mỗi lần tải 6 tệp `.woff2`.
- Trong `ban-import-sau`, `@import` đứng sau `body { ... }`, nên theo quy tắc CSS nó là vị trí không hợp lệ. Trình duyệt không tạo CSSRule `@import` và không tải Google Fonts.
- Trong `ban-moi-kieu`, HTML và CSS đều không nhúng Google Fonts. Vì vậy tên phông trong `font-family` là tên yêu cầu, không đồng nghĩa phông đó đã được tải; trình duyệt dùng Georgia/Arial dự phòng.
- Câu thơ trong `blockquote` là nghiêng bằng `font-style: italic`. Khi không có tệp chữ nghiêng riêng (ví dụ `ban-link` chỉ yêu cầu Merriweather 700 và Source Sans 400), trình duyệt có thể dùng **synthesized italic** từ mặt chữ thường.

Thông báo sao chép từ trình kiểm CSS/CSS language service cho `ban-import-sau/css/style.css`:

```text
The @import rule must precede all other valid at-rules and style rules in a stylesheet (ignoring @charset and @layer).
```

Trong DevTools, kiểm tra xác nhận thêm: `CSSStyleSheet.cssRules` không chứa `CSSRule.IMPORT_RULE` và giá trị `imports = 0`.

## 4. Chọn bản cho câu lạc bộ

Chọn **`ban-link`**.

1. Đây là cách tải phông rõ ràng nhất: Google Fonts CSS bắt đầu ngay trong `<head>`, trước `style.css`, và tải đủ Merriweather 700 cùng Source Sans 3 cho nội dung.
2. Hai lần đo đều tải thành công Merriweather 700 và Source Sans 3; ngược lại, `ban-import-sau` tải 0 phông do `@import` sai vị trí, còn `ban-moi-kieu` không có phông web nên chỉ dùng Georgia/Arial.