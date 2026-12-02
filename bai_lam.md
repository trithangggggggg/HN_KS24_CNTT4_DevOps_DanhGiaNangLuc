# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Trí Thắng  
Mã sinh viên:  
Lớp: HN_KS24_CNTT4  
Repository: https://github.com/trithangggggggg/HN_KS24_CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git
- [X] 4.1.2 Nginx
- [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile
- [ ] 4.2.2 docker-compose
- [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Sai đường dẫn build API | Thư mục app nằm ngoài junior | Đổi ./app thành ../app | `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | Sai cấu hình cổng database | DB_PORT là 5433 thay vì 5432 | Đổi DB_PORT thành 5432 | `curl http://localhost:8090/actuator/health` |
| 3 | API và PostgreSQL không chung network | Hai dịch vụ thuộc hai network khác nhau | Thêm network data cho API | `docker compose -f junior/docker-compose.yml logs api` |
| 4 | Sai mapping cổng Nginx | Nginx chạy cổng 80 nhưng mapping vào 8080 | Đổi thành 8090:80 | `curl -i http://localhost:8090/api/products` |
| 5 | API chưa chờ database sẵn sàng | Thiếu healthcheck và điều kiện khởi động | Thêm healthcheck và service_healthy | `docker compose -f junior/docker-compose.yml ps` |
| 6 | YAML báo mapping key already defined | Trùng services, volumes và networks | Xóa cấu hình trùng lặp | `docker compose -f junior/docker-compose.yml config -q` |

### Pipeline phát hành (release.yml): lỗi đã sửa

- Cấu hình pipeline chạy khi push tag deploy-*.
- Cấp quyền packages: write để push image.
- Chạy Gradle test trước khi build và push.
- Chuyển tên tài khoản GitHub thành chữ thường.
- Đăng nhập GHCR bằng GITHUB_TOKEN.
- Build và push image với tag deploy-1 và latest.
- Image: ghcr.io/trithangggggggg/shoplite-api:deploy-1.
- Đã tạo được container từ image phát hành.
- Khi kiểm tra healthcheck lần đầu gặp lỗi Connection reset by peer. Chưa xác nhận nguyên nhân và kết quả kiểm tra cuối cùng.
- Chưa xác định cụ thể lỗi của workflow ban đầu.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Hoàn thiện Nginx và PostgreSQL | Cấu hình container, port và volume | Giữ theo yêu cầu đề |
| 2 | Viết Dockerfile | Multi-stage build, JDK 17, JRE 17 và UID 1001 | Giữ để giảm kích thước image và không chạy bằng root |
| 3 | Viết Docker Compose | Sử dụng biến môi trường, volume và network | Giữ để kết nối và lưu trữ dữ liệu |
| 4 | Cấu hình CI | Chạy test, build JAR và upload artifact | Giữ theo yêu cầu đề |
| 5 | Sửa hệ thống production | Sửa đường dẫn build, cổng và network | Giữ vì phù hợp cấu hình thực tế |
| 6 | Thêm healthcheck | Sử dụng pg_isready, wget và service_healthy | Giữ để kiểm tra trạng thái dịch vụ |
| 7 | Xử lý lỗi YAML | Xóa các khối cấu hình trùng lặp | Giữ để sửa lỗi cú pháp |
| 8 | Cấu hình Release | Build và push image lên GHCR khi tạo tag deploy-* | Giữ theo yêu cầu phát hành |
| 9 | Xử lý Connection reset by peer | Chờ ứng dụng khởi động và kiểm tra log | Chưa xác nhận nguyên nhân |

### Phần nâng cao

- Chỉ gateway mở cổng ra ngoài.
- Cấu hình restart unless-stopped cho các dịch vụ.
- Giới hạn bộ nhớ API 512 MB.
- Chạy test trước khi push image.
- Bổ sung tag latest.
- Chưa hoàn thiện APP_VERSION theo tag phát hành.

### Ghi chú

Chưa xác nhận đầy đủ kết quả healthcheck của hệ thống junior và image phát hành. Các lệnh kiểm chứng trong báo cáo là các lệnh dùng để kiểm tra, không đồng nghĩa với việc tất cả đã chạy thành công.