# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** ChấmNhanh với giá **3.900.000 đồng/tháng cho 600 bài + 5.500 đồng/bài vượt**, vì NPV cơ sở là **3,51 tỷ đồng** nhưng kịch bản xấu là **-3,23 tỷ đồng**. Thử 10 trung tâm trong 60 ngày.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | **1.619 đồng** | Sheet 1, B24 |
| Biên lợi nhuận gộp | **68,9%** | Sheet 4, C7 |
| LTV ÷ CAC | **11,40 lần** | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | **2,94 lần** | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | **1,95 tháng** | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | **4,72 tháng** | Sheet 4, D12 |
| NPV 24 tháng | **3.513.140.540 đồng** | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | **-3.233.780.896 đồng** | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Không hết tiền trong 24 tháng | Sheet 5, D47 |

## Slide 3 · Rủi ro

Biến nguy hiểm nhất là **doanh thu bình quân giảm 20%**, làm NPV giảm khoảng **2,91 tỷ đồng** so với cơ sở. Theo dõi doanh thu/khách, churn và CAC mỗi tuần. NẾU NPV cơ sở hoặc xấu dưới 0 trong 2 tháng trên 10 trung tâm, THÌ dừng mở rộng và thiết kế lại gói. KHÔNG THÌ không hạ phí vượt dưới giá sàn và không bỏ giáo viên kiểm tra.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
