# Technical Stack

- **Backend:** Spring Boot, Spring Data JPA, Hibernate, Resilience4j
- **Database:** PostgreSQL
- **Caching:** Redis
- **Cloud & Infrastructure (AWS):** EC2, S3, VPC
- **CI/CD:** Jenkins



# DDD STRUCTURE
<img width="584" height="511" alt="Screenshot 2026-11-14 at 17 01 56" src="https://github.com/user-attachments/assets/63f8f436-2477-4b86-b073-a1a39dc181ea" />

- **Start:** Khởi chạy ứng dụng, cấu hình hệ thống và đăng ký Dependency Injection (DI).
- **Controller:** Tiếp nhận HTTP Request, gọi Application và trả HTTP Response.
- **Application:** Điều phối các Use Case, kết nối Domain và Infrastructure để xử lý nghiệp vụ.
- **Domain:** Chứa Entity, Value Object và các quy tắc nghiệp vụ cốt lõi.
- **Infrastructure:** Triển khai các thành phần kỹ thuật như Database, Repository, Cache, Message Queue và External API.

# Protect Level 1 - CircuitBreaker
<img width="1512" height="955" alt="circuit-breaker-drawio" src="https://github.com/user-attachments/assets/3f97d99a-8bdc-4a23-8e02-d97f3ed62fa3" />
