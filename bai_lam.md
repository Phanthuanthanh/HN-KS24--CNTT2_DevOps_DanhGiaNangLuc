# Bài làm DevOps – ShopLite

Họ tên: Phan Thuận Thành
Mã sinh viên: PTIT-HN-176
Lớp: KS24-CNTT2
Repository: https://github.com/Phanthuanthanh/HN-KS24--CNTT2_DevOps_DanhGiaNangLuc.git

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo không tìm thấy thư mục build `./app` | Đường dẫn `build: ./app` trong `junior/docker-compose.yml` được tính từ thư mục `junior/` nên tìm `junior/app` không tồn tại | Sửa `build: ./app` thành `build: ../app` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | `api` không kết nối được tới PostgreSQL (`Connection refused` trong `docker compose -f junior/docker-compose.yml logs api`) | Hai lỗi đồng thời: `DB_PORT` đặt sai là `"5433"` (Postgres chạy cổng `5432`) và `postgres` nằm ở network `data` còn `api` chỉ nằm ở network `backend` | Sửa `DB_PORT: "5432"`, gắn thêm network `data` cho `api` (giữ `backend` cho `gateway` ↔ `api`) | `docker compose -f junior/docker-compose.yml logs api` và `curl -s http://localhost:8090/actuator/health` trả `"db":{"status":"UP"}` |
| 3 | Gọi `http://localhost:8090` báo `Empty reply from server` / không phản hồi dù `gateway` đang chạy | `junior/docker-compose.yml` ánh xạ cổng `"8090:8080"` nhưng Nginx trong `junior/nginx/default.conf` đang `listen 80;` | Sửa `ports` của `gateway` từ `"8090:8080"` thành `"8090:80"` | `curl -i http://localhost:8090/api/products` trả HTTP `200` |
| 4 | Lần đầu khởi động trên volume trống, `api` có thể lỗi kết nối Postgres rồi phải restart; thiếu trạng thái `healthy` | `depends_on` mặc định chỉ đợi container `postgres` chạy chứ chưa đợi Postgres sẵn sàng nhận kết nối, và chưa khai báo `healthcheck` | Thêm `healthcheck` (`pg_isready` cho `postgres`, `wget` `/actuator/health` cho `api`), dùng `depends_on: postgres: condition: service_healthy` cho `api` và `api: condition: service_healthy` cho `gateway` | `docker compose -f junior/docker-compose.yml ps` thấy cả `postgres` và `api` ở trạng thái `healthy`, `docker inspect` thấy `RestartCount` của `api` bằng `0` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner:** `runs-on: ubuntu-lastest` → sửa thành `ubuntu-latest`.
2. **Sai thư mục chạy Gradle test:** `./gradlew test` chạy ở thư mục gốc nên không thấy `app/gradlew` → cấu hình `working-directory: app` và tách riêng job `test` (kèm `gradle/actions/setup-gradle@v4`), job `image` dùng `needs: test` để chỉ đẩy image khi test xanh.
3. **Sai registry đăng nhập GHCR:** `registry: ghcr.com` → sửa thành `ghcr.io`.
4. **Thiếu quyền ghi GitHub Packages:** bổ sung `permissions: contents: read, packages: write` để `GITHUB_TOKEN` push được image lên GHCR.
5. **Sai đường dẫn Dockerfile:** `file: Dockerfile` khi `context: ./app` làm action tìm `./Dockerfile` ở gốc repo → sửa thành `file: ./app/Dockerfile`.
6. **Lỗi tên owner viết hoa trên GHCR & bổ sung nâng cao:** chuẩn hoá `GITHUB_REPOSITORY_OWNER` về chữ thường (`${GITHUB_REPOSITORY_OWNER,,}`), gắn thêm tag `:latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` (`ARG APP_VERSION` / `ENV APP_VERSION`) để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích log lỗi và chẩn đoán nguyên nhân hệ thống `junior/` không chạy được khi dùng `docker compose -f junior/docker-compose.yml up` | Chỉ ra 4 lỗi: sai build context `../app`, sai `DB_PORT` `5433`→`5432`, tách rời network `data`/`backend`, lệch cổng Nginx `8080`→`80`; gợi ý thêm `healthcheck` và `condition: service_healthy` | **Giữ** phần sửa lỗi và `healthcheck` vì khớp trực tiếp log; **sửa** lệnh healthcheck của `api` từ `curl` sang `wget` do image runtime Alpine không cài sẵn `curl` |
| 2 | Cách giới hạn bộ nhớ cho service `api` và giữ bảo mật cổng trong `junior/docker-compose.yml` | Gợi ý giữ chỉ `gateway` mở cổng `8090`, đặt `restart: unless-stopped` cho cả 3 service và dùng `deploy.resources.limits.memory: 512M` cho `api` | **Giữ** vì phù hợp chuẩn Compose v2; kiểm chứng bằng `docker compose -f junior/docker-compose.yml config` và `docker inspect` thấy giới hạn RAM được áp dụng đúng |
| 3 | Kiểm tra các lỗi trong `.github/workflows/release.yml` và cách gắn tag `latest` + truyền tên tag vào `/api/version` | Chỉ ra lỗi `ubuntu-lastest`, `ghcr.com`, `working-directory: app`, `file: ./app/Dockerfile`, `permissions: packages: write`, chuyển `repository_owner` sang chữ thường, dùng `needs: test` và `ARG APP_VERSION` | **Giữ** toàn bộ phần sửa lỗi; **sửa** bước lấy chữ thường dùng `${GITHUB_REPOSITORY_OWNER,,}` cho gọn thay vì thêm action bên ngoài, và giữ mặc định `ARG APP_VERSION=dev` trong `app/Dockerfile` để không ảnh hưởng lúc build local |
