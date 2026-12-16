# Nhóm 4 – Danh sách sửa trước khi nộp (IE221)

*Cập nhật 16/12/2026 · Người lập: Nguyễn Gia Bảo (Người B)*

## Tổng quan

Còn 13 việc cần làm trước khi nộp ngày 26/12. Riêng phần code nên chốt trước 24/12. Mỗi việc đã được đối chiếu với code trên nhánh main (commit `c4c3270`, 14/12) và với file `Nhom04_Bao_cao.docx` bản ngày 16/12.

## A. Code và dữ liệu mẫu

### A1. Đổi mật khẩu mọi tài khoản mẫu thành `12345678` (bắt buộc)

Thầy yêu cầu tài khoản mẫu dùng mật khẩu `12345678`. Hiện seed vẫn tạo mật khẩu `<username>@123`, nên thầy gõ `admin / 12345678` sẽ nhận 401 (đã chạy thử).

1. `database/init/02_transform_schema_and_seed.sql`: đổi `crypt('admin@123', ...)` và `crypt('testuser@123', ...)` ở dòng 32-33, cùng `crypt(u.uname || '@123', ...)` ở dòng 43 và 62, thành `crypt('12345678', gen_salt('bf', 10))`. Sửa luôn các comment ghi `<username>@123`.
2. `tests/`: 31 chỗ đăng nhập bằng `admin@123`, `testuser@123`, `manoj.pareek@123` và các mật khẩu `<username>@123` khác (trong 7 file test; tìm chuỗi `@123`) đổi thành `12345678`.
3. `README.md` (mục 5.2 và bảng tài khoản ở mục 6), `docs/README_DEMO.md` và các file Postman: đổi mật khẩu theo.
4. Seed chỉ chạy khi volume còn trống, nên phải chạy `docker compose down -v` rồi `docker compose up -d` mới có mật khẩu mới. Sau đó chạy `pytest`, phải còn 38/38 pass.

### A2. Đưa thư mục `postman/` lên GitHub (nên làm)

`docs/README_DEMO.md` hướng dẫn import 4 file kịch bản trong `postman/`, nhưng thư mục này không có trong repo (`.gitignore` không chặn, chỉ là chưa commit). Thầy yêu cầu sản phẩm tái lập được, và máy demo dự phòng cũng cần các file này. Commit 4 file `.json` sau khi đã đổi mật khẩu ở A1.

### A3. Xóa 3 dòng import không dùng (nên làm)

Không ảnh hưởng chạy, nhưng thầy đọc code dễ hỏi "dòng này để làm gì". Xóa xong chạy lại `pytest`.

- `app/schemas/playlist.py` dòng 2: `from h11 import Data`
- `app/services/playlist_service.py` dòng 2: `from pydantic import HttpUrl`
- `app/db/session.py` dòng 2: `from sqlalchemy import engine`

## B. Báo cáo Word

### B1. Rút Giới thiệu còn tối đa 10 dòng (bắt buộc)

Thầy yêu cầu Giới thiệu gồm 2 đoạn, tổng cộng không quá 10 dòng. Bản hiện tại dài 17 dòng. Bản rút gọn dưới đây giữ đủ 3 ý của đoạn 1 (làm gì, làm thế nào, kết quả) và đoạn minh bạch:

> Chúng tôi xây dựng hệ thống backend quản lý âm nhạc dưới dạng RESTful API, cho phép tra cứu thư viện nhạc, quản lý playlist và lịch sử nghe, tạo playlist từ mô tả tiếng Việt và quản trị dữ liệu. Hệ thống dùng FastAPI và PostgreSQL trên Docker theo kiến trúc phân tầng, gọi Groq API để hiểu mô tả của người dùng. Kết quả gồm 9 bảng dữ liệu, 17 chức năng, 40 API endpoint và 38 ca kiểm thử tự động bằng pytest.
>
> Về tính minh bạch, dữ liệu nền lấy từ Chinook Database và được chúng tôi chuẩn hóa lại thành 9 bảng. Chúng tôi dùng Google Gemini (Antigravity) và \[các công cụ AI khác, xem B2\] để tra cứu, gợi ý code và ca kiểm thử, rà soát lỗi và biên tập báo cáo; mọi phần có AI hỗ trợ đều được đọc hiểu và kiểm tra lại bằng pytest và Swagger UI trước khi nộp.

Dán vào rồi đếm lại trong Word: phải từ 10 dòng trở xuống.

### B2. Ghi đủ mọi công cụ AI đã dùng (bắt buộc)

Đoạn minh bạch hiện chỉ ghi Google Gemini (Antigravity). Thiếu tính minh bạch bị trừ điểm, và thầy hay hỏi "dùng AI ở phần nào". Bảo đã dùng thêm Claude để rà soát báo cáo, đối chiếu code và ôn tập. Khoa bổ sung công cụ mình đã dùng, nếu có.

### B3. Sửa câu mã lỗi ngay sau Bảng 3 (bắt buộc)

Câu hiện tại kể 6 loại lỗi rồi ghép "lần lượt" với 7 mã, nên "giới hạn tần suất" bị ghép nhầm với 422. Sửa thành:

> Các lỗi xác thực, phân quyền, không tìm thấy, xung đột dữ liệu, dữ liệu không hợp lệ, vượt giới hạn tần suất và lỗi dịch vụ ngoài trả về lần lượt các mã 401, 403, 404, 409, 422, 429 và 503.

### B4. Sửa 2 câu mô tả GroqClient và cách test chatbot (bắt buộc)

Router gọi `ChatbotService(db)` mà không truyền GroqClient, nên ChatbotService luôn tự tạo GroqClient trong `__init__`. Câu "truyền vào khi khởi tạo" sai so với code. Test thật dùng `monkeypatch.setattr(GroqClient, "extract_criteria", fake_extract)`, tức là thay một phương thức chứ không thay cả đối tượng.

- **Mục 4.2**, câu bắt đầu "Riêng ChatbotService tách phần giao tiếp…", sửa thành:

> Riêng ChatbotService tách phần giao tiếp với dịch vụ ngoài sang lớp GroqClient do chính nó tạo trong hàm khởi tạo (quan hệ hợp thành), đồng thời giữ một PlaylistService để đọc chi tiết playlist vừa tạo; nhờ tách riêng GroqClient, khi chạy pytest có thể thay phương thức gọi Groq bằng hàm giả lập mà không cần kết nối mạng.

- **Mục 5.2**, sửa "lớp GroqClient được thay bằng đối tượng giả lập" thành "phương thức extract\_criteria của GroqClient được thay bằng hàm giả lập (monkeypatch của pytest)".

### B5. Hoàn thiện Phụ lục tóm tắt kết quả (bắt buộc)

Thầy đọc phụ lục này ngay sau Giới thiệu.

- Dòng 3: đổi mọi mật khẩu thành `12345678` (sau khi làm A1).
- Dòng 5: bỏ dấu phẩy cuối câu, thêm số trang chứa Hình 5.
- Dòng 7: thay "Trang \[điền số trang sau khi chèn hình\]" bằng số trang thật. Đọc số trang trong Word, vì xuất bằng phần mềm khác số trang có thể lệch.
- Dòng 2: đổi nhãn "Giải pháp" thành "Giải pháp lập trình" cho đúng tên dòng trong template.

### B6. Sửa chữ "khác rỗng" trong Bảng 1 (nên làm)

Câu dẫn của Bảng 1 nói đây là ràng buộc cài trực tiếp tại PostgreSQL. Nhưng trong SQL, `name` của artist, genre, media\_type và `title` của album chỉ có NOT NULL; việc chặn chuỗi rỗng nằm ở Pydantic (`min_length=1`). Thầy hỏi "ràng buộc khác rỗng viết ở đâu trong SQL" thì không chỉ ra được. Sửa "name khác rỗng và duy nhất" thành "name bắt buộc (NOT NULL) và duy nhất", và "title khác rỗng" thành "title bắt buộc (NOT NULL)".

### B7. Hình 4: vẽ PlaylistService giống GroqClient (nên làm)

GroqClient vẽ hình thoi đặc (hợp thành) là đúng với code, giữ nguyên. PlaylistService cũng được ChatbotService tạo trong `__init__` và giữ làm thuộc tính (`self.playlist_service = PlaylistService(db)`), nhưng đang vẽ là `<<use>>` nét đứt. Thầy dễ hỏi "cùng tạo trong `__init__`, sao hai quan hệ khác nhau". Đổi mũi tên này thành hình thoi đặc, khớp với câu mới ở B4.

### B8. Hình 2: bỏ nhãn "(Could)" và nét đứt của UC-13 (nên làm)

UC-13 đã cài đặt đầy đủ, nhưng hình vẫn vẽ nét đứt kèm "(Could)" và phải thêm một câu giải thích. Trong tài liệu phân tích, UC-12 cũng là Could mà lại vẽ nét liền, nên dễ bị hỏi vì sao khác nhau. Vẽ UC-13 nét liền, bỏ nhãn, và xóa câu "Riêng UC-13 vẽ nét đứt…" ở mục 3.1.

## C. Ảnh phụ lục và tài liệu demo

### C1. Chụp lại ảnh PL2 đến PL5 (bắt buộc)

Sau khi đổi mật khẩu ở A1, các ảnh đang hiện `@123` sẽ không khớp với hệ thống nộp. Ngoài ra ảnh còn hai lỗi riêng:

- **PL4 (tìm kiếm bài hát):** request GET nhưng tab Body vẫn gửi kèm username và mật khẩu của tài khoản bị khóa `manoj.pareek`, sót lại từ request trước. Thầy nhìn thấy sẽ hỏi "API tìm kiếm cần đăng nhập à, sao gửi tài khoản bị khóa". Chụp lại với Body: none và không gắn token, để thấy đây là API công khai.
- **PL3 và PL5:** dính thanh "Thinking..." của Postman AI. Đóng khung AI trước khi chụp.

Chụp lại cả loạt một lần, trên database vừa dựng lại, và chuyển Postman sang giao diện sáng (Settings → Themes → Light). Thầy yêu cầu màn hình để chế độ sáng khi thuyết trình, và ảnh nền sáng in ra cũng dễ đọc hơn.

Sửa chú thích cho rõ kết quả:

| Hình | Chú thích mới |
| --- | --- |
| PL3 | Đăng nhập bằng tài khoản bị khóa bị chặn (403 Forbidden) trên Postman. |
| PL4 | Tìm kiếm bài hát công khai kết hợp lọc, sắp xếp và phân trang (200 OK) trên Postman. |
| PL6 | Tạo playlist bằng chatbot qua Groq API (201 Created) trên Postman. |

Chú thích PL6 hiện còn thiếu dấu cách sau "PL6."

### C2. Sửa `docs/README_DEMO.md` cho khớp báo cáo (nên làm)

Cột "Ảnh báo cáo" đang đánh số theo bản cũ, lệch với báo cáo hiện tại. Người demo đối chiếu theo README sẽ mở nhầm hình.

| Kịch bản | README đang ghi | Đúng theo báo cáo |
| --- | --- | --- |
| KB1 Xác thực | PL2 | PL2, PL3 |
| KB2 Tra cứu | PL3 | PL4 |
| KB3 Phân quyền | PL5 | PL5 |
| KB4 Chatbot | PL4 | PL6 |

Đổi luôn câu mở đầu "5 ảnh minh chứng" thành "6 ảnh", và bảng tài khoản mẫu sang mật khẩu `12345678`.

## Thứ tự làm và kiểm tra cuối

Làm code trước, vì ảnh và Phụ lục tóm tắt phụ thuộc vào mật khẩu mới.

1. Làm A1, A2, A3. Chạy `docker compose down -v`, `docker compose up -d`, rồi `pytest` (38/38 pass). Push lên main, chốt code trước 24/12.
2. Chụp lại ảnh PL2 đến PL5 (C1) trên database vừa dựng lại. Sửa README\_DEMO (C2).
3. Sửa Word theo B1 đến B8, chèn ảnh mới, rồi mới điền số trang ở Phụ lục tóm tắt (B5), vì chèn ảnh xong số trang mới cố định.
4. Xuất PDF và rà theo danh sách dưới đây.

- [ ] Đăng nhập `admin / 12345678` trên Swagger UI thành công.
- [ ] `pytest` báo 38 passed.
- [ ] Mật khẩu giống nhau ở seed, test, README, README\_DEMO, Postman và Phụ lục tóm tắt.
- [ ] Mở bằng Word: Giới thiệu là mục 1, Kết luận là mục 6, câu "Mục 4.3 (Hình 5)" trỏ đúng.
- [ ] Giới thiệu không quá 10 dòng; Phụ lục tóm tắt không còn chữ "\[điền số trang…\]".
- [ ] Tên file bắt đầu bằng tên nhóm: `Nhom04_Bao_cao.docx`, `Nhom04_Bao_cao.pdf`, `Nhom04_Slide.pptx`, `Nhom04_Slide.pdf`. Không nén, không nộp dạng thư mục.
