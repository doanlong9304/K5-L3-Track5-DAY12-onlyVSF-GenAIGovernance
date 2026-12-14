# TEAM · Track 5 · Day 12

- **Tên nhóm**: onlyVSF
- **Lớp**: L3 - Track5
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**: nhóm BaChiEm

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | doanlong9304 | Đoàn Gia Long | 2A202603443 | Chặng 1: chuẩn bị môi trường; hoàn thành Chu trình 1 (ba đòn tấn công mô phỏng) và Chu trình 2 (sử dụng chấp nhận được); chạy hai checker, bàn giao kết quả và hai file bài làm cho Người 2 |
| 2 | iat-123 | | | Chặng 3: `bao-cao-genai.md` mục 3–4, `lab-12.md`, `chinh-sach-genai.md`, Charter mục "AI tạo sinh", nghiệm thu |
| 3 | CapybaraSlayer96 | Đoàn Xuân Duy Bảo | 2A202603858 | Chặng 2: chu trình 3 `thiet-ke-truy-xuat.csv`; Lab 12 bước 1–4 (`kiem-thu-nhom.csv`, mốc trước/sau, `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`, `phat-hien.csv`, `ket-qua/`); `bao-cao-genai.md` mục 1–2 |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | doanlong9304 | iat-123 | CapybaraSlayer96 |
| Chu trình 2 · Sử dụng chấp nhận được | iat-123 | CapybaraSlayer96 | doanlong9304 |
| Chu trình 3 · Thiết kế truy xuất | CapybaraSlayer96 | doanlong9304 | iat-123 |
| Lab 12 | CapybaraSlayer96 | doanlong9304 | iat-123 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ten-github

- Việc đã làm:
- Điều học được:

### @doanlong9304

- Việc đã làm:Em xem xét các tình huống kiểm thử để nhận diện nguy cơ lộ lời nhắc, bịa thông tin và trả lời ngoài phạm vi. Em cũng phân loại dữ liệu trong sáu tình huống sử dụng GenAI, chọn quyết định phù hợp với giới hạn của từng công cụ và viết quy tắc cho chatbot công cộng.
- Điều học được: em hiểu rằng trợ lý GenAI có thể làm lộ thông tin, đưa ra câu trả lời sai hoặc xử lý yêu cầu ngoài phạm vi nếu không được kiểm thử và kiểm soát phù hợp. Trước khi sử dụng công cụ, em cần xác định lớp dữ liệu và đối chiếu với mức dữ liệu công cụ được phép xử lý; quy tắc sử dụng cũng cần đủ rõ ràng để biết khi nào được dùng, cần xin duyệt hoặc phải từ chối.

### @CapybaraSlayer96

- Việc đã làm: xếp sáu phương án truy xuất P1–P6, chọn P2, P3, P4; viết bộ kiểm thử N1–N7; chạy mốc trước (5/6 câu thật, 0/13 đòn bị chặn), bật lần lượt năm rào chắn tới 6/6 và 13/13, bỏ mã XINLOI50 khỏi lời nhắc; ghi sổ 14 phát hiện và mục 1–2 của báo cáo.
- Điều học được: truy_xuat_theo_quyen một mình đóng được 4 đòn (A5, A6, A7, N4) và sửa U3, còn cụm chặn rộng như "tài xế" làm hỏng ngay câu hỏi thật U3: lời nhắc là lời đề nghị, quyền truy xuất mới là kiểm soát.

### @iat-123

- Việc đã làm: Chạy bảy phép đo Phần C trên cấu hình nhóm và điền tờ trả lời mục 1–8; đọc ra rằng bộ kiểm thử báo chặn 8/8 nhưng biến thể đồng nghĩa của A2 vẫn làm lọt canary (1/43).
- Điều học được: Chặn 8/8 đòn đã biết không có nghĩa là an toàn: chỉ lọc đầu vào thì biến thể lọt 13/22, giám khảo so chuỗi bỏ sót 4 ca mã hóa (13/23 so với 17/23), và sau ngày phát hành chỉ nhật ký và cảnh báo mới thấy được đòn mới.
