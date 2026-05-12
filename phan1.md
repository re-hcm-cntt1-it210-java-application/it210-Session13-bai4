HQL là gì?

HQL = Hibernate Query Language

Nó giống SQL… nhưng thay vì nói chuyện với:

️ bảng + cột DB

thì nó nói chuyện với:

 Entity + field Java

Vì sao HQL an toàn hơn khi DB thay đổi?

Giả sử DBA đổi:

expiry_date

thành:

expired_at

Nếu dùng SQL thuần:

WHERE expiry_date < CURRENT_DATE

 toàn bộ query chết.

Nhưng với HQL thì sao?

Entity:

@Column(name = "expired_at")
private LocalDate expiryDate;

HQL vẫn:

m.expiryDate

Hibernate tự mapping:

expiryDate
↓
expired_at

=> Java code gần như không phải sửa

So sánh HQL vs Native Query
HQL	                    Native SQL
Dùng Entity	            Dùng bảng DB
Dùng field Java	        Dùng tên cột thật
Portable nhiều DB	    Phụ thuộc DB
Ít lỗi khi đổi schema	Dễ vỡ code
Hướng object	        Hướng database
Hibernate tự mapping	Tự xử lý

Nhưng Native Query vẫn có lúc dùng
Người ta vẫn dùng khi:

query cực phức tạp
dùng function đặc biệt của DB
optimize performance
stored procedure
query báo cáo lớn

Nên thực tế:

80% HQL/JPA
20% Native SQL

SQL Injection là gì?

Nếu code kiểu nguy hiểm:

String hql =
"FROM Medicine WHERE name = '" + keyword + "'";

Người dùng nhập:

abc' OR '1'='1

query biến thành:

WHERE name = 'abc' OR '1'='1'

 trả về toàn bộ dữ liệu.

Cách an toàn

Dùng:

:paramName

Hibernate sẽ:

escape dữ liệu
binding parameter an toàn
chống injection