# Ghi chú yêu cầu của Giảng viên — Đồ án môn Kỹ thuật lập trình Python (IE221)

> **Mục đích file:** Tổng hợp đầy đủ ghi chú yêu cầu trực tiếp từ giảng viên (đối chiếu với `Template_IE221_New.docx`, `Slide.pptx` và bản `Tong_quan_do_an_He_thong_quan_ly_am_nhac.pdf`) để nhóm cùng xem xét, thống nhất trước khi triển khai tiếp.
>
> **Trạng thái:** Đã hoàn tất ghi chép — **đang đợi phản hồi / góp ý từ thành viên nhóm.**

---

## 1. Tổng quan sản phẩm cần nộp

Nhóm cần nộp **3 sản phẩm chính**: **Báo cáo**, **Slide thuyết trình**, và **Source code / Demo**.

| Sản phẩm | Định dạng nộp | Lưu ý bắt buộc |
| :--- | :--- | :--- |
| **1. Báo cáo** | `.docx` và `.pdf` (file mềm, không in) | Tải đúng `Template_IE221_New.docx` về làm trên Word (sai template **-2 điểm**) |
| **2. Slide thuyết trình** | `.pptx` và `.pdf` | Nhanh gọn lẹ, trình bày dạng gạch đầu dòng, không ghi GVHD |
| **3. Code & Dữ liệu** | Nộp trực tiếp | Chạy được ngay, có sẵn tài khoản mẫu (`12345678`) |

### Quy định nộp bài
- Đặt tên file bắt đầu bằng tên nhóm (VD: `NhomXX_Bao_cao.docx`, `NhomXX_Bao_cao.pdf`, `NhomXX_Slide.pptx`...).
- **KHÔNG nén file** (`.zip`/`.rar`), **KHÔNG nộp dạng folder**, **KHÔNG gom toàn bộ lên Google Drive**.
- Nếu có file/dataset **> 60 MB** *(template ghi 50–60 MB)*: upload riêng phần đó lên Google Drive ở chế độ **ai cũng có thể tải về không cần đăng nhập**, sau đó tạo 1 file `.docx` dán link vào để nộp (VD: `NhomXX_Dataset.docx`).

---

## 2. Yêu cầu chi tiết cho Báo cáo (`Template_IE221_New.docx`)

> **Nguyên tắc chấm điểm:** Đọc báo cáo phải **tái lập được**.
> **Thứ tự đọc của giảng viên:** `Giới thiệu` → `Phụ lục tóm tắt kết quả` → `Mô tả CSDL` → các mục còn lại.

### Quy định hình thức & độ dài
- **Số trang nội dung chính:** Tối thiểu **5 trang**, không quá **10 trang** *(dài hơn 10 trang vẫn chấp nhận)* tính từ *Giới thiệu → CSDL → Các nội dung khác → Kết luận*. **Không tính** bìa, tài liệu tham khảo và các phụ lục.
- **Số lượng mục:** Nên chia thành khoảng **6–7 mục lớn** — **Kết luận nên là mục thứ 6 hoặc thứ 7**.
- **Bìa & danh sách thành viên:**
  - **Xóa bỏ** đoạn *"Chú ý: Đây là mẫu RÚT GỌN dùng cho Báo cáo Đồ án Môn học của GV..."* và xóa các hàng dư trong bảng.
  - **Đặt tên đề tài** theo công thức: **`Động từ + Cơ sở (công cụ/framework lớn nhất hoặc bao hàm) + Lĩnh vực`** → đọc qua là biết làm gì, dùng công cụ gì, ở lĩnh vực nào. *(Hạn chế dùng từ "Nghiên cứu").*
  - **KHÔNG ghi tên GVHD** (cả trong báo cáo lẫn slide — ghi bị trừ điểm).
  - Không có *Lời cảm ơn, Tóm tắt, Mục lục*.
- **Trừ điểm cần tránh:**
  - Sai Template: **-2 điểm**
  - Sai style Tài liệu tham khảo: **-1 điểm**
  - Vi phạm các điều không nên làm (ghi GVHD, thiếu tính minh bạch, chèn code/ảnh màn hình vào nội dung chính...): **-0.5 điểm/lần**
  - Copy nguyên văn trên Internet: **0 điểm**

### Cấu trúc nội dung từng mục

1. **Mục 1 — GIỚI THIỆU (Bắt buộc, không đổi tên tiêu đề):**
   - Viết thành **2 đoạn**, tổng cộng **≤ 10 dòng** (hoặc nửa trang), xưng hô ngôi **"chúng tôi"** hoặc dùng **thể bị động**.
   - **Đoạn 1:** Trả lời gọn 3 ý: *Đề tài là gì / làm cái gì?* → *Làm như thế nào (công cụ, giải pháp)?* → *Tóm tắt kết quả đạt được?* (Không cần giải thích "tại sao làm đề tài này").
     - *Lưu ý AI:* Được phép dùng AI hỗ trợ, nhưng **nhắc AI không được bịa kết quả**.
   - **Đoạn 2 (Tính minh bạch — bắt buộc, thiếu bị trừ điểm):** Nêu rõ cách nhóm dùng AI / tài liệu tham khảo. Nếu tự phân tích thiết kế không tham khảo thì ghi rõ các phần tự tạo ra.

2. **Mục 2 — MÔ TẢ CƠ SỞ DỮ LIỆU:**
   - Có thể dùng **Class Diagram**, tân từ, hoặc các phương pháp của môn CSDL / Quản lý thông tin để giải thích (có thể dùng chứng minh trong CSDL).
   - **Trước mỗi hình bắt buộc phải có câu dẫn**, sau hình phải có mô tả/giải thích giá trị của hình.
   - **KHÔNG trình bày cơ sở lý thuyết.**

3. **Các mục 3 → 5 (hoặc 3 → 6) — Tự lên tiêu đề & tự thiết kế:**
   - Trình bày sơ đồ lớp, sơ đồ chức năng, các tính năng tích hợp, thiết kế hệ thống, kiến trúc triển khai, kiểm thử...
   - **KHÔNG đưa code** vào nội dung chính (nếu cần thì để ở *Phụ lục code*).
   - **KHÔNG chụp màn hình sản phẩm** đưa vào nội dung chính (để ở *Phụ lục hình*).

4. **Mục 6 hoặc 7 — KẾT LUẬN (Bắt buộc):**
   - Độ dài: **từ 10 dòng đến nửa trang**.
   - Nội dung: Tóm tắt quá trình & kết quả đạt được; nêu rõ **chức năng hài lòng nhất**; nêu hạn chế (nếu có).
   - **TUYỆT ĐỐI KHÔNG ghi hướng phát triển.**

5. **TÀI LIỆU THAM KHẢO:**
   - Không bắt buộc theo chuẩn quốc tế (dùng đúng style trong template, sai style bị -1 điểm).
   - Cách ghi: `Họ tên tác giả (nhiều quá thì ...) + Tên bài tham khảo + Năm`.
   - Với link web: dài 2–3 dòng thì ghi link gốc, quá dài thì lấy link trang chủ.
   - **KHÔNG ghi** nguồn từ YouTube, Facebook, mạng xã hội, Wikipedia, blog công nghệ...
   - Nếu không tham khảo thì ghi rõ các phần tự mình tạo ra.

6. **CÁC PHỤ LỤC:**
   - **Phụ lục tóm tắt kết quả (BẮT BUỘC — thầy đọc ngay sau Giới thiệu):**
     - Ghi đầy đủ bảng tóm tắt: Chủ đề, Giải pháp lập trình, Các loại user (**tạo sẵn tài khoản**, mật khẩu đề xuất: **`12345678`**), Số lượng chức năng, Chức năng hài lòng nhất *(ghi rõ trang/mục sơ đồ thiết kế)*, Số lượng API, API hài lòng nhất, Kiểm thử (có/không, loại gì).
   - **Phụ lục phân công nhiệm vụ (BẮT BUỘC):** Ghi trung thực, chi tiết nhiệm vụ từng thành viên.
   - **Phụ lục hình / Phụ lục code:** Chứa ảnh chụp minh chứng kết quả, test Postman/Swagger/pytest và code trích dẫn (nếu muốn kèm).

---

## 3. Yêu cầu Slide & Buổi thuyết trình / Vấn đáp

### Slide (`Slide.pptx`)
- Trình bày **nhanh gọn lẹ**, dùng **các gạch đầu dòng**, thiết kế hiệu ứng đẹp, **KHÔNG ghi GVHD**.
- Bố cục gợi ý:
  - Slide bìa → Giới thiệu thành viên *(không bắt buộc)* → Nội dung → **Giới thiệu (1 slide)** → **Nội dung chính (≤ 10 slide: CSDL, kiến trúc, chức năng hài lòng nhất)** → **Kết quả (1–2 slide: kết quả & hạn chế)** → Q&A.
- Thời lượng dự kiến: **Thuyết trình 8 phút + Demo 8 phút** (kết hợp vấn đáp).

### Checklist chuẩn bị khi lên báo cáo
- [ ] Dùng **duy nhất 1 laptop** để thuyết trình (nên mang theo 1 máy dự phòng).
- [ ] **Mở sẵn:** file Word báo cáo, file Slide thuyết trình, cửa sổ Source code.
- [ ] **Màn hình code chuyển sang chế độ sáng (Light mode)**.
- [ ] **Chạy sẵn sản phẩm (code / server)** trước khi tới lượt trình bày.
- [ ] Có sẵn các tài khoản mẫu (Admin, User) với mật khẩu **`12345678`** để demo nhanh.

---

## 4. Điểm cần đối chiếu với file Tổng quan dự án & Chờ nhóm phản hồi

Khi đối chiếu ghi chú của thầy với file `Tong_quan_do_an_He_thong_quan_ly_am_nhac.pdf` hiện tại, có một số điểm cần thống nhất lại:

1. **Bỏ mục "Hướng phát triển" trong Báo cáo:**
   - Trong file PDF (Mục 7, trang 11) đang ghi báo cáo có *"nhận xét và hướng phát triển"*.
   - **Cần sửa:** Theo yêu cầu thầy và template, **không ghi hướng phát triển** trong Kết luận.
2. **Mật khẩu tài khoản seed mẫu (`12345678`):**
   - Trong `seed.py` và *Phụ lục tóm tắt kết quả*, nên tạo sẵn tài khoản Admin và Registered User dùng mật khẩu **`12345678`** đúng như thầy gợi ý (vừa thỏa mãn điều kiện ≥ 8 ký tự ở `FR-01`).
3. **Chốt tên đề tài chuẩn công thức của thầy:**
   - Công thức: `Động từ + Cơ sở + Lĩnh vực`.
   - *Gợi ý để nhóm xem xét:* **"Xây dựng hệ thống quản lý âm nhạc qua RESTful API ứng dụng FastAPI"** (hoặc tương đương, đảm bảo ≤ 3 dòng chữ in hoa trên bìa).
4. **Cấu trúc 6–7 mục cho báo cáo (để Kết luận rơi vào mục 6 hoặc 7):**
   - *Gợi ý khung mục:*
     1. Giới thiệu
     2. Mô tả cơ sở dữ liệu
     3. Phân tích yêu cầu và phân quyền
     4. Kiến trúc hệ thống và đặc tả API
     5. Cài đặt và kiểm thử (pytest, Postman, Docker)
     6. Kết luận *(hoặc tách mục 5 thành Cài đặt & Kiểm thử để Kết luận ở mục 7)*
5. **Các câu hỏi cần chốt với giảng viên** *(giữ nguyên theo Mục 8 của file PDF)*:
   - Xác nhận dùng CSDL Chinook (8 bảng sau khi lọc + thêm `app_user`), giữ tên bài hát/nghệ sĩ quốc tế + Việt hóa danh mục & thêm nhạc Việt, tỷ giá `1 USD = 25.000 VNĐ`, gộp `Regular User`, quyền sửa của Admin, và việc Chatbot/Lịch sử là tùy chọn.

---

> **Nhờ anh xem qua các mục trên và phản hồi giúp em** (đặc biệt phần tên đề tài, khung 6–7 mục báo cáo và phần tài khoản seed `12345678`) để hai anh em chốt thống nhất trước khi làm tiếp nhé!
