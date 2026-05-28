# Hướng dẫn đóng góp nội dung cho website AcLab+

Tài liệu này dành cho các thành viên AcLab+ (đồng sáng lập, thành viên cốt lõi, affiliate, RA) muốn cập nhật nội dung trên website. Người không biết Git có thể đọc Mục 1, người biết Git làm theo Mục 2.

---

## Mục 1. Cập nhật nội dung qua giao diện GitHub (không cần Git CLI)

Phù hợp khi anh chị chỉ cần sửa văn bản, không thay đổi cấu trúc website.

### Bước 1: Tạo tài khoản GitHub

Truy cập [github.com](https://github.com) → "Sign up". Dùng email tổ chức (nếu có) hoặc email cá nhân.

### Bước 2: Yêu cầu quyền truy cập

Gửi tên tài khoản GitHub của anh chị tới [info@aclab.plus](mailto:info@aclab.plus) để được thêm vào tổ chức `aclab-plus`.

### Bước 3: Sửa file trên web

1. Truy cập [github.com/aclab-plus/aclab-plus](https://github.com/aclab-plus/aclab-plus).
2. Mở thư mục → tìm file `.qmd` cần sửa (ví dụ `news/posts/2026-06-15-bai-moi.qmd`).
3. Bấm icon bút chì (Edit) ở góc trên bên phải.
4. Sửa nội dung trong giao diện web.
5. Ở dưới cùng, gõ mô tả ngắn việc đã làm (ví dụ "Cập nhật bài tin tuyển dụng").
6. Bấm "Commit changes" → "Commit directly to the main branch".
7. Trong 2–3 phút, website tự cập nhật.

### Bước 4: Tạo file mới (ví dụ thêm bài tin)

1. Vào thư mục `news/posts/`.
2. Bấm "Add file" → "Create new file".
3. Đặt tên file: `2026-MM-DD-slug-bai.qmd` (ví dụ `2026-06-15-seminar-kinh-te-luong.qmd`).
4. Copy template từ một bài có sẵn (ví dụ `2026-05-29-tai-khoi-dong.qmd`).
5. Sửa nội dung.
6. Commit như bước trên.

---

## Mục 2. Workflow cho người biết Git

### Clone repository

```bash
git clone https://github.com/aclab-plus/aclab-plus.git
cd aclab-plus
```

### Cài Quarto (nếu chưa)

Theo hướng dẫn ở `README.md`.

### Quy trình thường ngày

```bash
# Pull cập nhật mới nhất
git pull

# Tạo branch cho việc đang làm (tùy chọn nhưng khuyến nghị)
git checkout -b add-new-post

# Sửa file...
# Preview cục bộ
quarto preview

# Stage và commit
git add .
git commit -m "Add post: Seminar kinh tế lượng 15/06"

# Push lên GitHub
git push -u origin add-new-post

# Trên GitHub, mở Pull Request → review → merge
```

---

## Quy ước về nội dung

### Phong cách viết

- **Văn phong học thuật trung tính.** Tránh khẩu hiệu, tính từ rỗng, từ "đam mê", "say mê", "tinh hoa", "đột phá".
- **Câu cụ thể hơn câu tổng quát.** Thay vì "thúc đẩy phát triển bền vững", viết "đánh giá tác động của chương trình X đến thu nhập hộ gia đình ở tỉnh Y".
- **Không emoji** trên các trang chính thức.
- **Không sáng tác trích dẫn, số liệu, danh hiệu.** Nếu chưa xác minh, để [đang cập nhật] hoặc bỏ.

### Quy ước về đặt tên file

- Tên file viết thường, không dấu, dùng dấu gạch ngang.
- File tin tức bắt đầu bằng `YYYY-MM-DD-`.
- File ảnh: `tên-không-dấu.jpg` hoặc `.svg`.

### Quy ước về commit message

- Viết tiếng Việt hoặc tiếng Anh, đầu câu viết hoa.
- Mô tả ngắn (dưới 50 ký tự cho dòng đầu).
- Ví dụ: `Thêm bio Affiliate Fellow Nguyễn Hương Giang`, `Sửa lỗi typo trang Research themes`.

### Quy ước về bài tin tức (categories)

Sử dụng các category sau (tránh tạo category mới khi không cần):

- Thông báo
- Tuyển dụng
- Seminar
- Đào tạo
- Ấn phẩm
- Hợp tác
- Sự kiện
- Tổ chức

---

## Yêu cầu review trước khi public

Mọi nội dung mới hoặc thay đổi lớn cần được review bởi ít nhất một thành viên cốt lõi trước khi merge vào branch `main`:

- **Bài tin tức:** review bởi 1 thành viên cốt lõi.
- **Trang lõi (About, People, Research):** review bởi 2 đồng sáng lập.
- **Working paper:** quy trình bình duyệt riêng (xem trang Working Paper Series).

Để yêu cầu review, tạo Pull Request trên GitHub và tag người review.

---

## Câu hỏi và hỗ trợ

Mọi câu hỏi về workflow hoặc kỹ thuật gửi tới [info@aclab.plus](mailto:info@aclab.plus) với tiêu đề "Web content question".
