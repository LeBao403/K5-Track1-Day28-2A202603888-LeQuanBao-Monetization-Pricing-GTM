# Trạm 3 · Chi phí và giá (ô 2, phần số)

Mọi số lấy từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Số của đề A, tỷ giá 26.000đ/USD.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ | cost, B40 |
| Giá sàn (3 ×) | 5.462đ | price, B23 |
| Giá trần (cách bạn chọn) | 6.000đ mỗi hội thoại xong (12.600.000đ/tháng) | price, B30 |
| Giá bán đề xuất | 5.500đ | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp trong một tháng: API 2.012.400đ, retry 160.992đ (8%, ước tính), hạ tầng 1.200.000đ, HITL 450.000đ (QA đọc lại 5%). Chia nhầm cho 3.000 cuộc thử sẽ ra chi phí thấp hơn thực tế 30%.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): tư vấn viên của trung tâm xử lý 900 ca chuyển, còn nếu tôi nhận trọn gói thì chi phí mỗi job lên 4.392đ và giá sàn 13.176đ vượt trần 6.000đ.

## Giá trần: chọn cách nào

- Lý do chọn: theo nhân công (50-70% của 18.000.000đ) ra 9 đến 12,6 triệu/tháng, theo giá trị (10-25% của 324.000.000đ) ra 32,4 đến 81 triệu, chênh hơn 6 lần ở mức cao; tôi chọn nhân công vì chủ trung tâm tự kiểm được bằng bảng lương, còn con số đăng ký khóa học chưa tách được công của AI.

Vì sao giá 5.500đ: nó nằm giữa sàn 5.462đ và trần 6.000đ. Bán ở trần thì trung tâm trả 12.600.000đ cộng 90 giờ xử lý ca chuyển (5.400.000đ theo đơn giá 60.000đ/giờ), bằng đúng 18.000.000đ đang trả nên họ không có lý do đổi.

Chỗ yếu cần nói thẳng: ở giá 5.500đ trung tâm trả tổng khoảng 16.950.000đ, chỉ rẻ hơn 1.050.000đ. Nếu trung tâm vẫn phải giữ nguyên một tư vấn viên tối (9.000.000đ) thì tổng là 20.550.000đ, đắt hơn hiện tại. Lý do mua khi đó phải là trả lời ngay lúc 23h, và điều này cần pilot kiểm chứng.

## Ngưỡng sống còn

- Một câu: containment phải từ 57,9% để biên đạt 60% ở giá 5.500đ, eval hiện tại 70% nên còn dư 12,1 điểm; nếu tụt dưới ngưỡng, tôi sửa nội dung trả lời để tăng containment trước, chưa đổi giá.

## Độ nhạy (vùng nháp cột G, H tab `price`)

| Containment | 50% | 60% | 70% | 80% | 90% |
|---|---|---|---|---|---|
| Biên lãi gộp | 53,7% | 61,4% | 66,9% | 71,0% | 74,3% |

Số có thể giết mô hình là giá mô hình: nếu gấp đôi thì biên còn 48,1%, dưới mức nguy hiểm 50%. Retry chưa đo: nếu là 20% thay vì 8% thì biên còn 64,8% và ngưỡng containment lên 61,6% (price H19, H20).

Chưa tính: công triển khai ban đầu cho từng trung tâm (nhập học phí, lịch, nối Zalo OA), phí của Zalo OA nếu startup trả, chi phí chạy lại eval sau mỗi lần cập nhật. Cần đo trong pilot.
