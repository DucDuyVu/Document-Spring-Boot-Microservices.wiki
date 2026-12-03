## 1. SAGA PATTETN
- Là 1 mẫu thiết kế kiến trúc được sử dụng để quản lý các dịch vụ phân tán (Distributed Transactions) trong hệ thống Microservices.
(1 nghiệp vụ cần nhiều Microservicee phối hợp xử lý, SAGA giúp điều phối các bước thực hiện và xử lý khi 1 bước nào đó thất bại)
Example: 
SAGA - luồng chuyển tiền giao dịch
 1. Transaction Service 
    Khởi tạo giao dịch, lưu trạng thái PROCESSING.
 2. Account Service
    Trừ 5 triệu đồng từ tài khoản A
 3. Fraud Detection Service
    Kiểm tra giao dịch có dấu hiệu gian lận không ?
 4. Accoun Service 
    Cộng 5 triệu đồng vào tài khoản B
 5. Transaction Service 
    Cập nhật trạng thái giao dịch thành COMPLETED.
Nhưng nếu có lỗi xảy ra thì sao ?
Giả sử : B1_Trừ tiền ở account A thành công
         B2_Phát hiện giao dịch gian lận
         B3_Không được phép chuyển tiền cho B
Lúc này cần hoàn tiền cho A => SAGA phát huy tác dụng
      ## 1. Forward Transaction (Giao dịch xuôi)
      Là các bước nghiệp vụ được thực hiện theo thứ tự bình thường
      Ex: Trừ từ A -> Kiểm tra gian lận -> Cộng tiền B
      ## 2. Compensating Transaction (Giao dịch bù trừ)
      Là hành động nghiệp vụ được thực hiện để khắc phục tác động của những bước đã thành công khi quy trình thất bại
       Ex: Trừ tiền A (Thành công) -> KIểm tra gian lận (có gian lận) -> Hoàn tiền cho A
Note: Compensating Transaction không phải Rollback Database thông thường
