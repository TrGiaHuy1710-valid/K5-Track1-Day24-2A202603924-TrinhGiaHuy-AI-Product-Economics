# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn đề và lập mô hình | AI đọc khung CS9, đối chiếu ba đề giả định và đề xuất dùng ChấmNhanh với đơn vị 1 bài viết. | Tôi chọn Đề bài 2, nhập các số theo bảng đề và ghi nguồn ở từng dòng. | Đối chiếu trực tiếp với `docs/02-ba-de-gia-dinh.md`, không gắn số ước lượng thành số đo thật. |
| Tính chi phí, giá và kịch bản | AI hỗ trợ kiểm tra công thức, diễn giải LTV/CAC, NPV, độ nhạy và soạn 5 câu quyết định. | Tôi nhập số vào workbook, giữ công thức gốc và quyết định thử nghiệm nhỏ vì kịch bản xấu âm. | Chạy `scripts/tom_tat.py`, xem lại số trong các sheet 1–7 và kiểm tra các mức cảnh báo tự tính. |
| Chuẩn bị slide | AI cô đọng số cơ sở/xấu thành ba slide. | Tôi đối chiếu từng số với workbook và giữ cảnh báo về trung tâm lớn, đối tác và giáo viên kiểm tra. | Chạy `scripts/kiem_nop_bai.py`; sửa câu đầu để có quyết định, giá và lý do bằng số. |
