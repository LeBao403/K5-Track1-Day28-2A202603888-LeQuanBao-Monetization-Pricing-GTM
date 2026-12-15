# Nhật ký hỗ trợ AI

Công cụ: Claude (Claude Code). Ngày dùng: 15/12/2026.

Phạm vi dùng AI: Claude soạn bản nháp toàn bộ bài (chọn đề, các file `.md`, công thức trong Excel), đọc slide bài giảng, tra trang giá, và chạy các câu hỏi phản biện theo prompt trong `docs/`. Excel tính số và các ô tự kiểm. Người phản biện cũng là công cụ đã soạn bản nháp.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Bước 0 · "Làm toàn bộ bài a-z" | Chọn đề A vì đề cho đủ số nhất | Chấp nhận | Đủ số cho chi phí, giá và kênh, ít phải tự giả định |
| Trạm 1 · Soạn và so hai câu định vị | Chọn "tư vấn viên AI trực tin nhắn buổi tối" thay vì "nền tảng chatbot" | Chấp nhận | Câu này rơi vào túi nhân sự đang chi 18 triệu/tháng, chủ trung tâm tự so được |
| Trạm 2 · Value metric: "Recommend a metric and attack my choice" | Autonomy trung bình nên ma trận nghiêng về usage; đề xuất thu theo hội thoại AI xử lý xong | Một phần | Giữ outcome hẹp; không thu theo lịch học thử vì chưa tách được công của AI, thêm trần chi tiêu tháng |
| Trạm 2 · Tra 2 sản phẩm thật | Intercom Fin 0,99 USD mỗi outcome; Tidio Lyro tính theo gói hội thoại | Chấp nhận | Có link và ngày tra 15/12/2026. |
| Trạm 3 · CFO stress test: "DENOMINATOR, TOKEN MATH, BREAKEVEN" | Chia cho 2.100 job hoàn thành ra 1.821đ, chia cho 3.000 chỉ ra 1.274đ; containment tối thiểu 57,9% | Chấp nhận | Khớp cost B40, B51 và price B34. |
| Trạm 3 · CFO stress test: "MISSING COSTS" | Thiếu công triển khai, phí Zalo OA, chi phí chạy lại eval | Chấp nhận | Ghi là chưa tính trong 3-cost-price.md; chưa có số nên không đưa số đoán vào Excel |
| Trạm 3 · CFO stress test: "THE ONE NUMBER THAT KILLS ME" | Giá mô hình gấp đôi thì biên còn 48,1% | Chấp nhận | Dưới mức nguy hiểm 50% (price H11), ghi vào phần độ nhạy |
| Trạm 3 · CFO stress test: retry | 8% có thể thấp; nếu 20% thì biên 64,8%, ngưỡng containment 61,6% | Một phần | Giữ 8% theo đề vì chưa có log; ghi mức 20% vào độ nhạy (price H19, H20) |
| Trạm 3 · Chọn biến thể HITL | Có thể bán trọn gói, nhận luôn ca chuyển người (biến thể B) | Từ chối | Giá sàn 13.176đ vượt trần nhân công 6.000đ (price H13) |
| Trạm 3 · Đặt giá bán | Đặt bằng trần 6.000đ để biên cao hơn | Từ chối | Trung tâm cộng 90 giờ xử lý ca chuyển thì vẫn trả đúng 18 triệu, không có lý do đổi |
| Trạm 4 · "Give me the strongest argument AGAINST my channel" | 444 USD/tháng nằm trong vùng chết; khách bỏ sau 3 tháng thì ngân sách CAC chỉ bằng 0,93 lần chi phí bán | Một phần | Giữ sales-led vì 12 tháng được 3,7 lần, 6 tháng 1,9 lần; ghi rủi ro vào 4-channel.md |
| Trạm 4 · So với cách BIVA làm trong slide | Sales-led tháng đầu rồi chuyển partner-led | Từ chối | Đề yêu cầu đúng 1 kênh; chia 30% cho EduManager làm biên còn 52,7% |
| Trạm 5 · Đóng vai IT và mua hàng | Câu yếu nhất: chưa chốt nhà cung cấp mô hình; 70% là containment, chưa phải tỷ lệ trả lời đúng | Chấp nhận | Viết thẳng cả hai trong 5-trust.md, báo cáo eval ghi "Chưa có" |
| Trạm 6 · Đọc thử One-Pager như người lạ (AI đóng vai, mentor cho phép) | Hỏi lại 3 chỗ: đơn vị của giá và số tiền mỗi tháng, lý do chọn kênh, phép tính tiết kiệm 1 triệu | Chấp nhận | Sửa cả 3 trên ONE-PAGER. Kém khách quan hơn người đọc thật |

## Số đã đối chiếu

| Con số | Ô trong Excel | Kết quả |
|---|---|---|
| Chi phí mỗi job 1.821đ | cost B40, B51 | Đạt, chia cho job hoàn thành |
| Giá sàn 5.462đ, trần 6.000đ, giá bán 5.500đ | price B23, B30, B6 | Giá bán nằm giữa sàn và trần |
| Biên lãi gộp 66,9% | price B21 | Trên mục tiêu 60% |
| Ngưỡng containment 57,9%, eval 70% | price B34, B33 | Dư 12,1 điểm |
| Ngân sách CAC 92.719.296đ | channel B16 | Bằng 3,7 lần chi phí bán |

## Giới hạn

Chưa có người ngoài kiểm lại giả định và chưa có số đo thật từ pilot. Các giả định cần đo đầu tiên là containment, tỷ lệ trả lời đúng, retry và thời gian khách ở lại.
