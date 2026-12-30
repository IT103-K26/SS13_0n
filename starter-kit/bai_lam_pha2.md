# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên: Phan Gia Hiển**
- **Lớp: CNTT1**
- **Link repository:** Chưa có; thêm sau khi tạo repository GitHub.
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT (Codex)
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** Chưa có link Share; cần thêm link của cuộc trò chuyện này khi chia sẻ.

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Thiếu `.hero-img { width: 100%; }` ở quy tắc gốc (trước dòng 29) | Dưới 768px ảnh hero vẫn chỉ rộng 45% như CSS Pha 1, dù đã xếp xuống dưới chữ. | Đặt `.hero-img { width: 100%; }` ở quy tắc gốc; từ 768px đặt lại `width: 45%`. |
| 2 | Dòng 25–27 chỉ đổi `flex-direction` của `.layout`, thiếu đặt lại `align-items` và `flex`/`width` của `.sidebar` | Dưới 1024px sidebar vẫn theo `align-items: flex-start` và `flex: 0 0 300px` của Pha 1, nên không rộng hết khung và có thể tạo khoảng trống. | Ở quy tắc gốc cho `.layout { align-items: stretch; }`, `.sidebar { flex: 0 1 auto; width: 100%; }`; từ 1024px khôi phục sidebar 300px và `align-items: flex-start`. |
| 3 | Dòng 58: `flex-basis: 33.33%` | Từ 1024px, ba thẻ cộng hai khoảng `gap: 1.5rem` vượt chiều rộng `.content`; hàng đầu chỉ có hai thẻ. | Đổi thành `flex-basis: 30%` để đủ ba thẻ trên một hàng. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 351 | Bên dưới | Không |
| 768px | 2 | 331,77 | Bên dưới | Không |
| 1280px | 3 | 246 | Bên phải | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Các số đo khớp yêu cầu Mục 4.7. Đã kiểm tra bằng Chrome ở đúng bề rộng viewport 390px, 768px và 1280px; chiều rộng thẻ đã gồm viền.
