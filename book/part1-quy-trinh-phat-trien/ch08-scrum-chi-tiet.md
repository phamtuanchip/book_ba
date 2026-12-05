# Chương 8: Scrum chi tiết: vai trò, sự kiện, artifact

## Mục tiêu học

- Gọi tên và giải thích được 3 vai trò, 5 sự kiện, 3 artifact của Scrum.
- Mô tả được một sprint điển hình diễn ra như thế nào từ đầu đến cuối.
- Xác định rõ BA tham gia vào sự kiện nào, đóng góp gì — kể cả khi BA không phải một vai trò
  "chính thức" được định nghĩa trong Scrum Guide.

## 8.1 Scrum là gì?

Trong buổi Planning của FoodNow, PO muốn khách xem được đơn đang giao; QA hỏi trạng thái nào xuất hiện khi nhà hàng hủy. Đó là câu hỏi của BA: làm rõ hành vi trước, rồi cùng đội quyết định lượng việc đủ để đạt mục tiêu.

**Scrum** là một khung làm việc lặp và tăng trưởng. Theo [Scrum Guide chính thức, 11/2020](https://scrumguides.org/scrum-guide.html), Sprint có độ dài cố định **một tháng hoặc ngắn hơn**. Trong Sprint, phân tích, thiết kế, xây dựng và kiểm thử có thể đan xen. Không chia Sprint thành một chuỗi bàn giao bắt buộc giữa BA, Dev và QA.

> Lưu ý quan trọng: **Scrum không định nghĩa vai trò "Business Analyst"** trong bộ tài liệu chính
> thức (Scrum Guide) — chỉ có Product Owner, Scrum Master, Developers. Trong thực tế, công việc
> BA vẫn tồn tại và cần thiết, thường được một người đảm nhận dưới danh nghĩa: chính PO kiêm luôn,
> một BA riêng hỗ trợ PO, hoặc một Developer kiêm phân tích. Sách này gọi chung người làm công
> việc đó là "BA" dù chức danh chính thức trong đội có thể khác.

## 8.2 Ba vai trò

```mermaid
flowchart LR
    PO["Product Owner<br/>Quyết định CÁI GÌ cần làm,<br/>và thứ tự ưu tiên"]
    SM["Scrum Master<br/>Đảm bảo đội tuân thủ<br/>và cải tiến quy trình Scrum"]
    DevTeam["Developers<br/>Quyết định LÀM THẾ NÀO,<br/>tự tổ chức thực hiện"]
    PO <--> DevTeam
    SM -.->|"hỗ trợ, gỡ vướng"| PO
    SM -.->|"hỗ trợ, gỡ vướng"| DevTeam
```

- **Product Owner (PO)**: chịu trách nhiệm tối đa hoá giá trị sản phẩm, quản lý Product Backlog,
  quyết định thứ tự ưu tiên. BA thường làm việc **rất sát** với PO — cung cấp phân tích để PO ra
  quyết định đúng (Chương 27).
- **Scrum Master (SM)**: không phải "quản lý dự án" theo nghĩa truyền thống — vai trò của SM là
  đảm bảo đội hiểu và áp dụng đúng Scrum, loại bỏ trở ngại (impediment) cho đội.
- **Developers**: bao gồm mọi người trực tiếp tạo ra sản phẩm (coder, tester, designer trong một
  số đội) — tự tổ chức, tự quyết định cách hoàn thành công việc trong sprint.

## 8.3 Năm sự kiện (Events)

```mermaid
flowchart TB
    Backlog["Product Backlog<br/>(luôn tồn tại, liên tục refine)"] --> SP["Sprint Planning<br/>(đầu sprint)"]
    SP --> Sprint["Sprint (1-4 tuần)"]
    Sprint --> DS["Daily Scrum<br/>(mỗi ngày, ~15 phút)"]
    DS --> Sprint
    Sprint --> SR["Sprint Review<br/>(cuối sprint, demo)"]
    SR --> Retro["Sprint Retrospective<br/>(cuối sprint, cải tiến quy trình)"]
    Retro --> SP
```

| Sự kiện | Mục đích | BA tham gia thế nào |
|---|---|---|
| **Sprint** | "Chiếc hộp" chứa mọi sự kiện khác, có độ dài cố định | BA làm việc liên tục trong suốt sprint, không chỉ ở đầu/cuối |
| **Sprint Planning** | Đội chọn các hạng mục từ Product Backlog đưa vào Sprint Backlog, thống nhất mục tiêu sprint | BA giải thích chi tiết yêu cầu, trả lời câu hỏi để đội ước lượng chính xác (Chương 27, 30) |
| **Daily Scrum** | Developers có 15 phút để xem tiến độ so với Sprint Goal và điều chỉnh kế hoạch | Nếu BA đang làm công việc của Sprint Backlog với tư cách Developers, tham gia như Developers. Nếu BA hỗ trợ từ ngoài đội, làm rõ yêu cầu ở trao đổi riêng khi cần |
| **Sprint Review** | Scrum Team cùng stakeholder xem kết quả Sprint, chuyện gì đã thay đổi và cần điều chỉnh gì; demo chỉ là một phần | BA chuẩn bị nội dung demo cùng đội, ghi nhận phản hồi để đưa vào backlog tiếp theo |
| **Sprint Retrospective** | Đội tự nhìn lại cách làm việc, đề xuất cải tiến | BA đóng góp góc nhìn về quy trình làm rõ yêu cầu có hiệu quả không |

## 8.4 Ba Artifact (sản phẩm/tài liệu)

| Artifact | Là gì | Liên quan đến BA |
|---|---|---|
| **Product Backlog** | Danh sách toàn bộ công việc cần làm cho sản phẩm, sắp theo ưu tiên, luôn thay đổi | BA/PO liên tục "refine" (làm rõ, chia nhỏ) các hạng mục trong backlog (Chương 24, 27) |
| **Sprint Backlog** | Tập con của Product Backlog được chọn cho sprint hiện tại, cộng với kế hoạch để hoàn thành | BA giúp làm rõ; Sprint Backlog gồm Sprint Goal, các mục được chọn và kế hoạch của Developers |
| **Increment** | Tổng các phần đã hoàn thành, đạt "Definition of Done", có thể release được | BA hỗ trợ kiểm hành vi nghiệp vụ. Increment phải đạt Definition of Done; Sprint Review không phải cổng phát hành |

## 8.5 Một sprint điển hình với FoodNow

Giả sử đội FoodNow làm Scrum, sprint 2 tuần, đang phát triển tính năng "theo dõi đơn hàng real-time":

1. **Sprint Planning (ngày 1)**: PO nêu mục tiêu và đề xuất User Story "Là khách hàng, tôi muốn xem trạng thái đơn hàng
   theo thời gian thực để biết khi nào đồ ăn tới" để thảo luận. BA phác bốn trạng thái dự kiến; Developers chọn phần việc khả thi và lập kế hoạch. Story point là cách làm tùy đội, không phải yêu cầu của Scrum.
2. **Trong sprint**: Dev code, gặp câu hỏi "nếu nhà hàng huỷ đơn giữa chừng thì hiển thị trạng thái
   gì?" — hỏi BA thay vì đoán. BA ghi một ví dụ đơn đã xác nhận rồi bị hủy; PO chốt hành vi ưu tiên, QA dùng ví dụ đó để kiểm thử.
3. **Sprint Review (cuối sprint)**: Demo tính năng cho đại diện quản lý chi nhánh (stakeholder),
   ghi nhận phản hồi: "cần thêm âm thanh thông báo khi đơn được giao xong" — đưa vào backlog cho
   sprint sau.
4. **Sprint Retrospective**: Đội nhận ra việc làm rõ yêu cầu về trạng thái đơn hàng lẽ ra nên làm
   kỹ hơn **trước** Sprint Planning (ở bước refinement) để tránh phát sinh câu hỏi giữa sprint.

## Bài tập

1. Vẽ lại timeline một sprint 2 tuần cho FoodNow theo mẫu ở mục 8.5, nhưng với một tính năng khác:
   "khách hàng đặt lại đơn hàng cũ chỉ với 1 chạm". Ghi rõ BA làm gì ở mỗi sự kiện.
2. Giải thích vì sao Daily Scrum giới hạn 15 phút lại quan trọng — điều gì xảy ra nếu buổi họp này
   kéo dài thành 1 tiếng thảo luận sâu mỗi ngày?

## Sai lầm thường gặp

- **Biến Daily Scrum thành buổi báo cáo cho BA/PM**: Developers tự điều chỉnh kế hoạch. Câu hỏi nghiệp vụ cần thảo luận sâu được tách ra sau Daily.
- **Nhồi nhét quá nhiều làm rõ yêu cầu vào Sprint Planning**: nên làm ở bước refinement/backlog
  grooming **trước** Sprint Planning (Chương 27), để Sprint Planning chỉ còn việc thống nhất phạm
  vi và ước lượng, không phải ngồi phân tích yêu cầu từ đầu.
- **Coi Sprint Review là buổi "nghiệm thu chính thức"**: Sprint Review là để lấy phản hồi sớm, tinh
  chỉnh hướng đi — không thay thế UAT nếu hợp đồng hoặc tổ chức yêu cầu. UAT là quy ước của dự án; không phải cổng bắt buộc của Scrum (Chương 34).

## Tóm tắt & tiếp theo

Scrum tổ chức công việc qua Sprint với 3 vai trò (PO, SM, Developers), 5 sự kiện (Sprint, Planning,
Daily Scrum, Review, Retrospective) và 3 artifact (Product Backlog, Sprint Backlog, Increment) — dù
không có vai trò BA chính thức, công việc phân tích vẫn cần thiết xuyên suốt. Chương 9 sẽ giới
thiệu Extreme Programming (XP) — framework Agile tập trung vào **thực hành kỹ thuật**, thường được
kết hợp cùng Scrum.
