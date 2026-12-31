# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:Trần Minh Hiển**
- **Lớp: CNTT3**
- **Link repository:https://github.com/hanuaa/HN-K26-CNTT3_GDWeb_H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):ChatGPT**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://chatgpt.com/share/6b35c1eb-1104-83ec-bd35-45b32d960274**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ ] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | @media (min-width: 768)|Từ 768px trở lên, Media Query không hoạt động vì thiếu đơn vị px. | Sửa thành @media (min-width: 768px)|
| 2 | @media (min-width: 1024px) kết hợp .card { flex-basis: 50%; }|Ở màn hình từ 1024px, thẻ card có thể chiếm 50% chiều rộng phần tử cha, nhưng không đảm bảo bố cục 2 cột nếu thiếu display: flex ở phần tử cha. |Thêm display: flex; flex-wrap: wrap; cho phần tử cha chứa card. |
| 3 | .hero, .card thiếu display: flex;| Ở mọi kích thước màn hình, flex-direction không có tác dụng nếu phần tử chưa được khai báo Flexbox.|Thêm display: flex; vào .hero và .card. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:



1. Ảnh có chiều cao cố định `300px`, có thể không đúng kích thước yêu cầu và làm ảnh bị méo.
2. Media Query `min-width: 768` thiếu đơn vị `px`, khiến quy tắc responsive không hoạt động.
3. Các phần tử `.hero` và `.card` thiếu `display: flex`, khiến `flex-direction` không có tác dụng.
4. `.card` có `flex-basis: 50%` nhưng chưa thiết lập `flex-wrap`, nên có thể không hiển thị đúng bố cục 2 cột như yêu cầu.
