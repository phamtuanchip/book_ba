---
name: viet-sach-chuyen-mon
description: Biên tập hoặc kiểm tra chương sách nghề BA tiếng Việt và tài liệu thực hành FoodNow.
---

# Viết sách BA để người đọc làm được việc

1. Đọc quy ước chương và mô tả FoodNow trong README, sau đó mở chương trước/sau, template và phụ lục liên quan. Không tự đổi ID yêu cầu, người phê duyệt, tên, mốc hoặc số liệu khi chưa kiểm tra tác động chéo.
2. Bắt đầu bằng một câu hỏi hoặc quyết định thật của BA; gọi tên người cần xác nhận và nêu bằng chứng để chốt. Tiếng Việt tự nhiên, xưng “bạn”, giải thích thuật ngữ khi xuất hiện; tránh giới thiệu chung chung và mục nào cũng cùng một nhịp. Không dùng số chữ làm thước đo.
3. Với yêu cầu, kèm ví dụ đúng/sai, trường hợp lỗi hoặc không chắc chắn, một acceptance criterion có đầu ra quan sát được và một câu tự kiểm. Khi trích template, đối chiếu ID giữa BRD/PRD, SRS, user story, RTM và UAT nếu chúng liên quan. Viết rõ bài tập minh họa không tự đổi baseline FoodNow.
4. Dẫn nguồn gốc cho phiên bản chuẩn, trích dẫn và thông tin thay đổi theo thời gian. Tách BABOK Guide khỏi The Business Analysis Standard; tách Scrum Guide khỏi các thực hành tùy đội, IEEE 830 lịch sử khỏi ISO/IEC/IEEE 29148. Không hứa điều kiện chứng chỉ hoặc tuân thủ pháp luật chỉ từ sách. Khi không xác minh được, ghi rõ giới hạn hoặc bỏ khẳng định.
5. Nếu đổi cấu trúc, giữ slug cũ nếu có thể và cập nhật manifest, điều hướng, đường dẫn template. Vì Pages phục vụ `dist/`, chạy `npm test` rồi đưa các HTML đổi thực sự vào commit. Build HTML không được xóa PDF cũ; chỉ công bố PDF mới nếu đã dựng và mở kiểm tra. Báo chương đã đọc sâu, lệnh đã chạy và giới hạn; không gọi kiểm HTML là kiểm hết nội dung hoặc sơ đồ.
