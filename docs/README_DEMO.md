# Hướng dẫn Demo trên Postman và Swagger UI

Tài liệu rút gọn phục vụ buổi trình diễn sản phẩm (~8 phút) tại địa chỉ mặc định `http://localhost:8000`, khớp với 6 ảnh minh chứng (`Hình PL1`–`Hình PL6`) tại mục **Phụ lục hình** của báo cáo.

## 1. Chuẩn bị nhanh trước giờ demo

1. Khởi chạy PostgreSQL 16 và máy chủ FastAPI:
   ```powershell
   docker compose up -d
   .\.venv\Scripts\Activate.ps1
   uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
   ```
2. Kiểm tra `http://localhost:8000/health` trả về `ok`, mở sẵn `http://localhost:8000/docs` (Swagger UI) và bảo đảm tệp `.env` có `GROQ_API_KEY` hợp lệ cùng kết nối mạng.
3. Chuyển Postman, trình duyệt và cửa sổ code sang **chế độ sáng (Light mode)**.

### Tài khoản mẫu có sẵn trong cơ sở dữ liệu

| Vai trò | Username | Password | Ghi chú |
| :--- | :--- | :--- | :--- |
| Quản trị viên (`admin`) | `admin` | `admin@123` | `user_id = 1` |
| Người dùng thường (`user`) | `testuser` | `testuser@123` | `user_id = 2`, sở hữu `playlist_id = 2` |
| Tài khoản bị khóa (`is_active = false`) | `manoj.pareek` | `manoj.pareek@123` | Kiểm thử chặn đăng nhập (`403`) |

### Cách gắn JWT nhanh

- **Trên Swagger UI (`/docs`):** Bấm nút **Authorize** ở góc trên bên phải, nhập `username` và `password` rồi bấm **Authorize**. Swagger UI sẽ tự gọi `/api/v1/auth/login` và gắn `Authorization: Bearer <token>` cho các endpoint cần đăng nhập.
- **Trên Postman:** Gọi `POST http://localhost:8000/api/v1/auth/login` với **Body** chọn `x-www-form-urlencoded` (hai khóa `username`, `password`), chép giá trị `access_token` rồi dán vào tab **Authorization → Type: Bearer Token** của các request cần quyền.

---

## 2. Bốn kịch bản demo và đối chiếu ảnh trong báo cáo

Trước khi chạy Postman, mở `http://localhost:8000/docs` để giới thiệu nhanh tổng quan 6 nhóm API và 40 endpoints (**Hình PL1**). Sau đó chạy lần lượt 4 kịch bản dưới đây (các request dùng **Auth** chọn đúng loại token đã lấy ở KB1; request công khai chọn **No Auth** và để **Body: none**):

| Thứ tự | Kịch bản | Method, URL & Body gửi | Kết quả kỳ vọng | Ảnh báo cáo |
| :---: | :--- | :--- | :--- | :---: |
| **KB1** (~2p) | **Xác thực JWT & trạng thái tài khoản** | `POST /api/v1/auth/login` (`x-www-form-urlencoded`):<br>• `username=testuser`, `password=testuser@123`<br>• `username=admin`, `password=admin@123`<br>• `username=manoj.pareek`, `password=manoj.pareek@123`<br>• *(Tùy chọn)* `GET /api/v1/auth/me` (Bearer `user_token`)<br>• *(Tùy chọn)* `PUT /api/v1/users/1` (Bearer `admin_token`, JSON `{"is_active": false}`) | `200 OK` (lấy `user_token`)<br>`200 OK` (lấy `admin_token`)<br>`403 Forbidden`<br>`200 OK` (không lộ `password_hash`)<br>`409 Conflict` (chặn tự khóa) | **Hình PL2**, **PL3** |
| **KB2** (~1,5p) | **Tra cứu & phân trang công khai** | **No Auth, Body: none**<br>`GET /api/v1/tracks?q=love&genre_id=1&sort_by=duration_ms&order=desc&page=1&page_size=5`<br>• *(Tùy chọn)* `GET /api/v1/tracks?page_size=200` | `200 OK` (`items` ≤ 5 bài Rock, kèm `total`)<br>`422 Unprocessable Entity` | **Hình PL4** |
| **KB3** (~2p) | **Phân quyền playlist & toàn vẹn xóa** | **Bearer `admin_token`**<br>• `PUT /api/v1/playlists/2`, JSON:<br>`{"name": "Thu doi ten", "description": "Kiem thu quyen sua"}`<br>• `DELETE /api/v1/artists/1` | `403 Forbidden` (chặn sửa playlist của `testuser`)<br>`409 Conflict` (nghệ sĩ đang có album) | **Hình PL5** |
| **KB4** (~2,5p) | **Chatbot Groq AI tạo playlist** | **Bearer `user_token`**<br>`POST /api/v1/playlists/generate-ai`, JSON:<br>`{"prompt": "5 bài nhạc Rock sôi động để chạy bộ", "limit": 5}`<br>• *(Tùy chọn)* Prompt không khớp bài nào | `201 Created` (`playlist` thật + `criteria` + `matched_count`)<br>`404 Not Found` (hoặc gửi > 5 lần/phút → `429`) | **Hình PL6** |

---

## 3. Khôi phục dữ liệu sạch trước khi lên báo cáo

Nếu chạy thử nhiều lần làm phát sinh playlist mới hoặc thay đổi dữ liệu, đưa cơ sở dữ liệu về trạng thái khởi tạo gốc bằng hai lệnh:

```powershell
docker compose down -v
docker compose up -d
```
