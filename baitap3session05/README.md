# Bài 3 Session 05 – Ghi log request tại API Gateway

`LoggingFilter` ghi đường dẫn gốc trước khi Gateway đổi đường dẫn và chuyển request tới Customer Service. Spring Boot tự thêm thời gian vào mỗi dòng log.

## Chạy thử trong IntelliJ với JDK 21

1. Chạy Eureka Server của `baitap1session04`. Trong `baitap2session04`, chạy `.\customer-service\start-postgres.ps1` rồi mở `CustomerServiceApplication` với **Program arguments** là `--spring.application.name=CustomerService --server.port=8092`.
2. Khi [Eureka](http://localhost:8761/) hiện `CUSTOMERSERVICE` ở trạng thái `UP`, dừng Gateway cũ nếu đang dùng cổng `8080`. Chạy `ApiGatewayApplication` của bài này.
3. Mở [GET /api/v1/auth/1](http://localhost:8080/api/v1/auth/1) và xem cửa sổ **Run** của Gateway. Mỗi lần gọi, console sẽ hiện dòng sau kèm thời gian.

```text
Incoming request to: /api/v1/auth/1
```

Gateway chuyển tiếp đến `/api/v1/customers/1`. Nếu khách hàng số 1 đã có trong PostgreSQL, trình duyệt sẽ nhận thông tin khách hàng.
