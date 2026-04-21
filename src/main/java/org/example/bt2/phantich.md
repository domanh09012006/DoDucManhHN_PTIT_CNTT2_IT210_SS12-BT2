Tại sao không cần ghi rõ số phiên bản (version)?
Trong Spring Boot, chúng ta sử dụng một cơ chế gọi là Bill of Materials (BOM) thông qua plugin
io.spring.dependency-management.

Tính đồng nhất: Spring Boot đã kiểm tra và chọn ra các phiên bản thư viện (như Hibernate, Jackson, Validation...) hoạt
động tốt nhất với nhau.

Tránh xung đột: Nếu bạn tự khai báo phiên bản lẻ tẻ, rất dễ dẫn đến tình trạng "Dependency Hell" (xung đột phiên bản
giữa các thư viện).

Dễ nâng cấp: Khi bạn nâng cấp phiên bản Spring Boot Parent, tất cả các thư viện con sẽ tự động được cập nhật lên phiên
bản tương ứng mà không cần sửa từng dòng code.