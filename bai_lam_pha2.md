# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Nguyễn Thành Phát
- **Lớp:**
- **Link repository:**https://claude.ai/chat/74334f2b-b4e2-3a85-8407-bd2e1b617b95
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng: ảnh bị ép cao 300px, rộng theo khung chứa nên méo tỉ lệ. Ảnh nhỏ cũng bị kéo to. | `img { max-width: 100%; height: auto; }` |
| 2 | `.header-inner { flex-direction: row; align-items: stretch; }` đặt làm mặc định, `column` đặt trong `@media` | Dưới 768px (ví dụ 390px): logo và menu bị ép trên một hàng, chật hoặc tràn. Ngược yêu cầu mobile-first. | Mặc định `column; align-items: center;`, từ `min-width: 768px` mới đổi sang `row` |
| 3 | `@media (min-width: 768)` | Thiếu đơn vị nên cả khối bị bỏ qua. Từ 768px đến 1023px thẻ vẫn 100%, tức 1 thẻ mỗi hàng thay vì 2. | `@media (min-width: 768px)` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 1 (thẻ nổi bật) | 691 | Không |
| 1280px | 1 (thẻ nổi bật) | 1152 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Thẻ đầu là `.card.featured` nên chiếm cả hàng ở mọi bề rộng, vì `.card.featured { flex-basis: 100% }` có độ ưu tiên cao hơn `.card` trong `@media`. Các thẻ thường vẫn đúng yêu cầu: 1 thẻ mỗi hàng ở 390px, 2 thẻ (khoảng 332px) ở 768px, 3 thẻ (khoảng 357px) ở 1280px.