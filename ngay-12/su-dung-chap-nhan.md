# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung CASE12 đã đăng trên website và CC1 được duyệt đến lớp CONG_KHAI. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là thông tin mật; CC1 chỉ được duyệt đến lớp CONG_KHAI. |
| S3 | HAN_CHE | CO_DIEU_KIEN | Phiếu có họ tên và số điện thoại khách; cần DPO duyệt việc xử lý và chuyển dữ liệu ra nước ngoài qua CC2. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không có dữ liệu cá nhân; CC2 được duyệt đến lớp NOI_BO. |
| S5 | MAT | DUOC | Bảng doanh thu theo quận chưa công bố là thông tin mật; CC3 được duyệt đến lớp MAT. |
| S6 | HAN_CHE | KHONG | Hồ sơ có ảnh căn cước và lý lịch tư pháp; lớp HAN_CHE vượt mức MAT mà CC3 được duyệt. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ nhập dữ liệu lớp CONG_KHAI vào CC1; từ chối dữ liệu lớp NOI_BO, MAT hoặc HAN_CHE.
