# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 11
- **Họ tên:**Phạm Quốc Đạt
- **Lớp:**CNTT1
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file maytra/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 2 / 3 / 4 thẻ mỗi hàng
- [X] Header xếp dọc dưới 768px, một hàng từ 768px
## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5 (`height: 300px;` trên `img`) | Mọi bề rộng (390px, 768px, 1280px): ảnh bị ép cao cố định 300px nên méo/bóp tỷ lệ hoặc cắt nội dung | Đổi sang `height: auto;` (hoặc `aspect-ratio` + `object-fit: cover;`) |
| 2 | Dòng 18–23 (`@media (min-width: 768px)` sau `1024px`, `.card { flex-basis: 31%; }`) | Từ 1024px trở lên (1280px): bị ghi đè ngược cascade nên thẻ vẫn 31% (3 thẻ/hàng) thay vì 4 thẻ/hàng | Xếp media query theo thứ tự tăng dần (`min-width: 768px` trước `1024px`) hoặc dùng Grid |
| 3 | Dòng 7–10 (`.header-inner` thiếu `display: flex;`) | Mọi bề rộng (< 768px và >= 768px): `flex-direction` và `align-items` không chạy, header không đổi bố cục theo breakpoint | Thêm `display: flex;` (kèm `gap` / `flex-wrap` nếu cần) |
## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 2 | ~171  | Không |
| 768px | 3 | ~224  | Không |
| 1280px | 4 | ~261 | Không |

