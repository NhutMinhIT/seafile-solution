# Seafile + OnlyOffice (Docker Compose)

Hướng dẫn này mô tả cách chạy stack Seafile kèm OnlyOffice bằng `docker compose` trên môi trường local, những gì các dịch vụ làm, và các mẹo cấu hình/sao lưu cơ bản.

## Tổng quan
- Dùng file: [docker-compose.yml](docker-compose.yml)
- Các service chính:
  - `db` (MariaDB): Cơ sở dữ liệu cho Seafile.
  - `memcached`: Cache cho Seafile.
  - `seafile`: Ứng dụng Seafile (web UI, sync server).
  - `onlyoffice-postgresql`: PostgreSQL cho OnlyOffice (chứa metadata nếu cần).
  - `onlyoffice-rabbitmq`: RabbitMQ cho hàng đợi OnlyOffice.
  - `onlyoffice`: OnlyOffice Document Server (trình soạn thảo tài liệu online).

Stack phù hợp để:
- Chạy demo / môi trường dev cho Seafile với khả năng chỉnh sửa văn bản bằng OnlyOffice.
- Triển khai nội bộ (self-hosted) cho chia sẻ/sync file và chỉnh sửa cộng tác.

Thư mục dữ liệu (đã mount vào container):
- [seafile-mysql/db](seafile-mysql/db)
- [seafile-data](seafile-data)
- [onlyoffice-postgresql](onlyoffice-postgresql)

## Yêu cầu trước khi chạy
- Docker Desktop (hoặc Docker Engine) và Docker Compose.
- Cổng trống: `8087` (Seafile web), `8088` (OnlyOffice web) — chỉnh trong `docker-compose.yml` nếu cần.
- Phân quyền file: Docker cần truy cập các thư mục data trên host.

Kiểm tra Docker:

```
docker --version
docker compose version
```

Nếu cần cấp quyền cho thư mục dữ liệu (macOS thường không cần chown, nhưng nếu lỗi quyền xảy ra):

```
sudo chown -R $USER:$(id -gn) seafile-data seafile-mysql onlyoffice-postgresql
```

## Cấu hình nhanh trước khi khởi động
- Mở `docker-compose.yml` ([docker-compose.yml](docker-compose.yml)) để tùy chỉnh:
  - `SEAFILE_SERVER_HOSTNAME`: đổi thành hostname/IP truy cập Seafile.
  - `SEAFILE_ADMIN_EMAIL`: email quản trị mặc định.
  - Thay mật khẩu DB nếu cần (đừng dùng mật khẩu mặc định trên production).
  - `SEAFILE_SERVER_LETSENCRYPT`: `false` theo mặc định (để bật cần cấu hình DNS/HTTPS và truy cập từ Internet).

## Chạy stack (môi trường dev / local)

1. Khởi động tất cả container (chạy trong thư mục chứa `docker-compose.yml`):

```
docker compose up -d
```

2. Kiểm tra trạng thái container:

```
docker compose ps
```

3. Xem log (ví dụ Seafile):

```
docker compose logs -f seafile
```

4. Truy cập giao diện web:
  - Seafile: `http://localhost:8087` (hoặc `http://<SEAFILE_SERVER_HOSTNAME>:8087` nếu đổi port/host)
  - OnlyOffice: `http://localhost:8088` (giao diện DocumentServer — để kiểm tra service)

5. Dừng stack:

```
docker compose down
```

## Sao lưu & phục hồi dữ liệu
- Dữ liệu DB và file được lưu trực tiếp trong các thư mục host (`seafile-mysql/db`, `seafile-data`, `onlyoffice-postgresql`).
- Để sao lưu an toàn: dừng container rồi copy/thực hiện snapshot các thư mục này.

Ví dụ sao lưu nhanh:

```
docker compose down
tar -czf seafile-data-$(date +%F).tgz seafile-data
tar -czf seafile-db-$(date +%F).tgz seafile-mysql
tar -czf onlyoffice-pg-$(date +%F).tgz onlyoffice-postgresql
```

Phục hồi: giải nén vào đúng các thư mục tương ứng (trước khi start container).

## Khắc phục sự cố thường gặp
- Nếu trang web không lên: kiểm tra `docker compose ps` và `docker compose logs -f <service>`.
- Lỗi quyền truy cập file: kiểm tra ownership/permission của thư mục data và gán cho user Docker host.
- Cổng bị chiếm dụng: đổi mapping port trong `docker-compose.yml`.
- Nếu DB đã có dữ liệu cũ và bạn muốn khởi tạo lại: xóa (hoặc di chuyển) thư mục `seafile-mysql/db` (chú ý sẽ mất dữ liệu)

## Nâng cao / production notes
- Không dùng volumes folder plain trên production mà dùng managed volumes hoặc external DB service (RDS, managed Postgres) nếu cần tính sẵn sàng.
- Đặt mật khẩu an toàn, bật HTTPS (dùng reverse proxy như Nginx/Traefik + Let's Encrypt).
- Cấu hình backup tự động cho DB và file storage.
- Cân nhắc đặt `JWT` cho OnlyOffice để bảo mật tích hợp editor.

## Lời khuyên nhanh
- Đây là cấu hình tiện lợi cho dev/demo. Trước khi đưa vào môi trường production, cần review bảo mật (mật khẩu, HTTPS, firewall), backup và giám sát.

