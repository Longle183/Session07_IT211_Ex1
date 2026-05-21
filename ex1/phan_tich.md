# Phân tích bài 1

Việc chèn code tính thời gian thủ công bằng System.currentTimeMillis() vào từng phương thức vi phạm nguyên tắc Separation of Concerns - Tách biệt mối quan tâm.

Lý do:
- TransactionService chỉ nên xử lý nghiệp vụ giao dịch.
- Việc đo thời gian thực thi là một chức năng phụ, thuộc về logging/monitoring.
- Khi chèn trực tiếp code đo thời gian vào từng method sẽ gây Code Tangling, tức là code nghiệp vụ bị trộn lẫn với code ghi log.
- Nếu nhiều phương thức đều phải đo thời gian, code sẽ bị lặp lại, khó bảo trì và khó mở rộng.

Giải pháp:
Sử dụng Spring AOP với @Around Advice để tách logic đo hiệu năng ra khỏi service.