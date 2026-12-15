# Trạm 5 · Vì sao họ tin (ô 4)

Đây là tình huống giả định. Các câu trả lời dưới đây là cam kết dự kiến đưa vào hợp đồng pilot, chưa phải thứ đã vận hành.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai. Trợ lý chỉ trả lời học phí và lịch từ bảng trung tâm đã duyệt, không tự hứa giảm giá. Không tìm thấy thông tin hoặc phụ huynh muốn gặp người thì chuyển tư vấn viên. Mọi hội thoại có log, đọc lại 5% mỗi tháng. Trung tâm tắt trợ lý được bất kỳ lúc nào và trả lời tay ngay trên Zalo OA. Số eval hiện có là containment 70% (tự xử lý xong), chưa phải tỷ lệ trả lời đúng; tỷ lệ đúng sẽ đo trong pilot.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Tin nhắn, tên, số điện thoại phụ huynh và thông tin học viên thuộc về trung tâm. Chúng tôi không dùng để huấn luyện mô hình. Nội dung được gửi tới API của nhà cung cấp mô hình để tạo câu trả lời; chỉ chọn nhà cung cấp có điều khoản không huấn luyện trên dữ liệu API và đính kèm điều khoản đó vào hợp đồng. Hiện chưa chốt nhà cung cấp.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Tin nhắn gốc vẫn nằm trên Zalo OA và fanpage do trung tâm sở hữu. Log và bảng nội dung của chúng tôi được xuất ra file CSV và giao lại trong 30 ngày, sau đó xóa. Chúng tôi báo trước ít nhất 30 ngày khi ngừng dịch vụ.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Le Quan Bao chạy bộ eval 200 hội thoại mẫu, deadline 05/01/2027 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Le Quan Bao viết bảng rủi ro, trách nhiệm và quyền dừng, deadline 29/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Le Quan Bao viết cổng pilot và luật tắt trợ lý, deadline 29/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: biên lãi gộp 66,9%, ngưỡng containment 57,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Le Quan Bao dựng bảng theo dõi containment, câu sai, giờ chuyển người, deadline 12/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản phác 4 con số ở mục dưới, số mẫu theo đề A |

## Báo cáo tháng gửi người giữ tiền

Số mẫu lấy từ đề A, chưa phải số vận hành.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Cuộc tư vấn không cần người | 2.100 trên 3.000 cuộc | Là số cuộc trung tâm không phải cử người, cũng là số bị tính tiền |
| Lịch học thử đặt qua trợ lý | 180 lịch | Gắn với tuyển sinh, nguồn học phí của trung tâm |
| Tiền phí so với lương ca tối | 11,55 triệu so với 18 triệu | Chủ trung tâm so trực tiếp với bảng lương |
| Giờ người cho ca chuyển | khoảng 90 giờ cho 900 cuộc | Khoản trung tâm vẫn tự trả, cho họ biết còn cần bao nhiêu người trực |
