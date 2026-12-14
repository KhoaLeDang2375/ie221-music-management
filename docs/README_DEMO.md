# Hướng dẫn Demo trên Postman và Swagger UI

Tài liệu rút gọn phục vụ buổi trình diễn sản phẩm (~8 phút) tại địa chỉ mặc định `http://localhost:8000`, đồng bộ với 4 kịch bản Postman dựng sẵn trong thư mục `postman/` và 5 ảnh minh chứng tại mục **Phụ lục hình** của báo cáo.

## 1. Chuẩn bị nhanh trước giờ demo

1. Khởi chạy PostgreSQL 16 và máy chủ FastAPI:
   ```powershell
   docker compose up -d
   .\.venv\Scripts\Activate.ps1
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```
2. Kiểm tra `http://localhost:8000/health` trả về `ok`, mở sẵn `http://localhost:8000/docs` (Swagger UI) và bảo đảm `.env` có `GROQ_API_KEY` hợp lệ cùng kết nối mạng.
3. Chuyển Postman, trình duyệt và cửa sổ code sang **chế độ sáng (Light mode)**.
4. Mở Postman → **Import** cả 4 tệp `.json` trong thư mục `postman/` (mỗi tệp đã gán sẵn `base_url = http://localhost:8000` và tự lưu JWT sau bước đăng nhập).

### Tài khoản mẫu có sẵn trong cơ sở dữ liệu

| Vai trò | Username | Password | Ghi chú |
| :--- | :--- | :--- | :--- |
| Quản trị viên (`admin`) | `admin` | `admin@123` | `user_id = 1` |
| Người dùng thường (`user`) | `testuser` | `testuser@123` | `user_id = 2`, sở hữu `playlist_id = 2` |
| Tài khoản bị khóa (`is_active = false`) | `manoj.pareek` | `manoj.pareek@123` | Kiểm thử chặn đăng nhập (`403`) |

> Trên **Swagger UI** (`/docs`), bấm nút **Authorize** ở góc trên bên phải và nhập `username`/`password` để gắn nhanh `Bearer Token`.

---

## 2. Bốn kịch bản demo và đối chiếu ảnh trong báo cáo

Trước khi chạy Postman, mở `http://localhost:8000/docs` để giới thiệu nhanh tổng quan 6 nhóm API và 40 endpoints (**Hình PL1**). Sau đó chạy lần lượt 4 bộ kịch bản:

| Thứ tự | Kịch bản & Tệp Postman | Request chạy trình diễn | Kết quả kỳ vọng | Ảnh báo cáo |
| :---: | :--- | :--- | :--- | :---: |
| **KB1** (~2p) | **Xác thực JWT & trạng thái tài khoản**<br>`postman/KB1_Xac_thuc_va_Trang_thai_tai_khoan.postman_collection.json` | 1.1 Login `testuser`<br>1.2 Login `admin`<br>1.3 Login `manoj.pareek`<br>1.4 `GET /api/v1/auth/me` *(tùy chọn)*<br>1.5 `PUT /api/v1/users/1` tự khóa *(tùy chọn)* | `200 OK` (lưu `user_token`)<br>`200 OK` (lưu `admin_token`)<br>`403 Forbidden`<br>`200 OK` (không lộ `password_hash`)<br>`409 Conflict` | **Hình PL2** |
| **KB2** (~1,5p) | **Tra cứu & phân trang công khai**<br>`postman/KB2_Tra_cuu_va_Phan_trang_cong_khai.postman_collection.json` | 2.1 `GET /api/v1/tracks?q=love&genre_id=1&sort_by=duration_ms&order=desc&page=1&page_size=5` (No Auth)<br>2.2 `GET /api/v1/tracks?page_size=200` *(tùy chọn)* | `200 OK` (`items` ≤ 5 bài Rock, kèm `total`)<br>`422 Unprocessable Entity` | **Hình PL3** |
| **KB3** (~2p) | **Phân quyền playlist & toàn vẹn xóa**<br>`postman/KB3_Phan_quyen_Playlist_va_Toan_ven_xoa.postman_collection.json` | 3.0 `[Chuẩn bị]` Login `admin`<br>3.1 `PUT /api/v1/playlists/2` (dùng `admin_token`)<br>3.2 `DELETE /api/v1/artists/1` (dùng `admin_token`) | `200 OK`<br>`403 Forbidden` (chặn sửa playlist người khác)<br>`409 Conflict` (nghệ sĩ đang có album) | **Hình PL5** |
| **KB4** (~2,5p) | **Chatbot Groq AI tạo playlist**<br>`postman/KB4_Chatbot_Groq_AI_Tao_Playlist.postman_collection.json` | 4.0 `[Chuẩn bị]` Login `testuser`<br>4.1 `POST /api/v1/playlists/generate-ai` (`"5 bài nhạc Rock sôi động để chạy bộ"`, `limit: 5`)<br>4.2 Prompt không khớp bài nào *(tùy chọn)* | `200 OK`<br>`201 Created` (`playlist` thật + `criteria` + `matched_count`)<br>`404 Not Found` (hoặc gửi > 5 lần/phút → `429`) | **Hình PL4** |

---

## 3. Khôi phục dữ liệu sạch trước khi lên báo cáo

Nếu chạy thử nhiều lần làm phát sinh playlist mới hoặc thay đổi dữ liệu, đưa cơ sở dữ liệu về trạng thái khởi tạo gốc bằng hai lệnh:

```powershell
docker compose down -v
docker compose up -d
```
