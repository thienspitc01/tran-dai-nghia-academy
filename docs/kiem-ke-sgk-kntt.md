# Kiểm kê SGK Kết nối tri thức với cuộc sống – Kiến TDN

Cập nhật: 05/12/2026

## 1. Phạm vi chuẩn

- Bộ sách: **Kết nối tri thức với cuộc sống**.
- Khối lớp: **1, 2, 3, 4, 5**.
- Từ năm học 2026–2027, Bộ GD&ĐT chọn Kết nối tri thức với cuộc sống làm bộ SGK sử dụng thống nhất toàn quốc theo Quyết định 3588/QĐ-BGDĐT ngày 26/12/2025.
- Nguồn pháp lý tham chiếu: https://xaydungchinhsach.chinhphu.vn/quyet-dinh-so-3588-qd-bgddt-ve-bo-sach-giao-khoa-giao-duc-pho-thong-su-dung-thong-nhat-toan-quoc-119251227145448874.htm

## 2. Số liệu kiểm tra trực tiếp trên Supabase

Dự án: Trần Đại Nghĩa Academy (fzssborgvgaxeeonzxrx), trạng thái ACTIVE_HEALTHY.

| Bảng dữ liệu | Tổng bản ghi | Đã xuất bản |
|---|---:|---:|
| primary_curriculum_units | 98 | 98 |
| primary_mock_exams | 100 | 100 |
| mock_exams | 30 | 30 |
| lessons | 513 | 513 |
| questions | 278 | 278 |

### Phân bố nội dung

- primary_curriculum_units: lớp 1–3 có 4 mảng môn học (Toán, Tiếng Việt, Tiếng Anh, Tự nhiên và Xã hội), mỗi môn có 4 chủ đề; lớp 4–5 có 5 mảng (Toán, Tiếng Việt, Tiếng Anh, Khoa học, Lịch sử và Địa lí), mỗi môn có 4 chủ đề. Mỗi lớp có thêm 2 bản ghi ôn tập học kỳ. Đây là **khung chủ đề ôn tập**, không phải số bài SGK.
- lessons: lớp 4 có 19 bài; lớp 5 có 494 bài; lớp 1–3 chưa có bài trong bảng này. Các bài hiện tại phần lớn là chuyên đề ôn luyện/tư duy, chưa được xác minh là tiêu đề bài SGK.
- questions: lớp 4 có 30 câu; lớp 5 có 248 câu; lớp 1–3 chưa có câu hỏi trong bảng này.
- primary_mock_exams: 100 đề, tương đương 20 đề mỗi khối lớp 1–5 theo cấu trúc bảng dữ liệu. Cần tiếp tục kiểm tra chất lượng từng câu, đáp án và độ phủ kiến thức.
- mock_exams: 30 đề tổng hợp đã xuất bản.

## 3. Số bài Toán và Tiếng Việt – thống kê sơ bộ theo mục lục tham khảo

Các số dưới đây là số bài được các trang tra cứu SGK công bố; cần đối chiếu lại với từng cuốn SGK hiện hành của NXB Giáo dục Việt Nam trước khi chốt là số chính thức. Một số nguồn có thể tính cả bài ôn tập, làm quen hoặc hoạt động.

| Lớp | Toán | Tiếng Việt |
|---|---:|---:|
| 1 | 41 | 145 |
| 2 | 75 | 66 |
| 3 | 81 | 68 |
| 4 | 73 | 70 |
| 5 | 75 | 70 |

Nguồn tra cứu mục lục:
- Toán 1: https://www.thaytro.vn/sgk/toan-1
- Toán 2: https://www.thaytro.vn/sgk/toan-2
- Toán 3: https://www.thaytro.vn/sgk/toan-3
- Toán 4: https://www.thaytro.vn/sgk/toan-4
- Toán 5: https://www.thaytro.vn/sgk/toan-5
- Tiếng Việt 1: https://www.thaytro.vn/sgk/tieng-viet-1
- Tiếng Việt 2: https://www.thaytro.vn/sgk/tieng-viet-2
- Tiếng Việt 3: https://www.thaytro.vn/sgk/tieng-viet-3
- Tiếng Việt 4: https://www.thaytro.vn/sgk/tieng-viet-4
- Tiếng Việt 5: https://www.thaytro.vn/sgk/tieng-viet-5

## 4. Kết luận kiểm kê

**Chưa thể xác nhận Kiến TDN đã bao phủ đủ SGK lớp 1–5.** Số lượng bản ghi hiện có không đồng nghĩa với số bài SGK được đối chiếu.

Các thiếu sót cần xử lý:
1. Lập danh mục từng cuốn SGK theo lớp, môn, tập và phiên bản.
2. Nhập mục lục chính xác: số bài, tên bài, học kỳ/chủ đề, trang.
3. Viết kiến thức trọng tâm riêng cho từng bài; không dùng chung đoạn mục tiêu mẫu để thay thế nội dung bài.
4. Gắn từng bài với câu hỏi theo 3 mức: nhận biết, thông hiểu, vận dụng; có đáp án và lời giải.
5. Bổ sung các môn còn thiếu theo chương trình từng lớp: Đạo đức, Âm nhạc, Mĩ thuật, Giáo dục thể chất, Hoạt động trải nghiệm; Tin học và Công nghệ ở các lớp có sách tương ứng; Tiếng Anh và các môn khoa học/xã hội theo từng khối.
6. Tách rõ **bài SGK** với **chuyên đề bổ trợ/ôn thi Trần Đại Nghĩa**.
7. Chỉ đánh dấu hoàn thành khi đã đối chiếu nguồn SGK và kiểm tra đủ nội dung, câu hỏi, đáp án.

## 5. Quy tắc chất lượng nội dung

Mỗi bài SGK trong Kiến TDN cần có:
- Mã lớp – môn – tập – bài và tên bài chính xác.
- Kiến thức trọng tâm theo từng ý nhỏ.
- Thuật ngữ, công thức/quy tắc hoặc mốc sự kiện cần nhớ.
- Ví dụ mẫu có lời giải từng bước.
- Lỗi học sinh thường mắc và cách tự kiểm tra.
- Ít nhất 10 câu luyện tập phân tầng, có đáp án và giải thích.
- Bài vận dụng gắn tình huống thực tế.
- Trạng thái kiểm duyệt và nguồn đối chiếu.

Tài liệu này là sổ kiểm kê ban đầu, không phải xác nhận hoàn thành toàn bộ nội dung SGK.
