# AcLab+ Website — Quarto Starter

Mã nguồn website của AcLab+ (Phòng thí nghiệm kinh tế thực nghiệm về phát triển, thương mại và chính sách công), dựng trên Quarto.

**Phiên bản 1.0** — Tháng 5/2026

---

## Mục lục

1. [Tổng quan](#tổng-quan)
2. [Cài đặt môi trường](#cài-đặt-môi-trường)
3. [Cấu trúc thư mục](#cấu-trúc-thư-mục)
4. [Workflow soạn thảo](#workflow-soạn-thảo)
5. [Preview cục bộ](#preview-cục-bộ)
6. [Triển khai lên hosting](#triển-khai-lên-hosting)
7. [Sửa nội dung không cần biết kỹ thuật](#sửa-nội-dung-không-cần-biết-kỹ-thuật)
8. [Các thao tác thường gặp](#các-thao-tác-thường-gặp)
9. [Sự cố thường gặp](#sự-cố-thường-gặp)

---

## Tổng quan

Trang web này được dựng bằng **Quarto** — một hệ thống xuất bản khoa học hiện đại của Posit (RStudio). Nội dung viết bằng Markdown (định dạng `.qmd`), được Quarto render thành HTML, và deploy thành trang tĩnh trên Cloudflare Pages / Netlify / GitHub Pages.

**Ưu điểm:**

- Miễn phí 100%, không phụ thuộc nền tảng.
- Trang tải rất nhanh (HTML tĩnh, không có database).
- Nội dung là file Markdown — dễ đọc, dễ sửa, dễ chuyển đổi định dạng.
- Có thể publish working paper từ cùng workflow (Quarto sang PDF + HTML cùng lúc).
- Hỗ trợ bilingual (Việt-Anh) ở mức core.

**Hạn chế:**

- Cần biết Markdown cơ bản (30 phút học).
- Cần Git để cộng tác nhiều người (1 buổi học).
- Không có giao diện kéo-thả như Elementor.

---

## Cài đặt môi trường

### Bước 1: Cài Quarto

Tải từ [quarto.org/docs/get-started](https://quarto.org/docs/get-started/).

- **Windows:** Tải file `.msi`, double-click cài đặt.
- **macOS:** Tải file `.pkg`, mở cài đặt.
- **Linux:** Tải file `.deb` (Ubuntu/Debian) hoặc `.rpm` (Fedora).

Sau khi cài, mở Terminal (hoặc PowerShell trên Windows) và chạy:

```bash
quarto --version
```

Nếu thấy phiên bản (ví dụ `1.5.57`), cài đặt thành công.

### Bước 2: Cài Git (nếu chưa có)

Tải từ [git-scm.com](https://git-scm.com/downloads).

Sau khi cài, thiết lập tên và email:

```bash
git config --global user.name "Tên của anh"
git config --global user.email "kien.do@aclab.plus"
```

### Bước 3: (Tùy chọn) Cài VS Code

Trình soạn thảo khuyến nghị cho Quarto: [code.visualstudio.com](https://code.visualstudio.com/).

Sau khi cài, vào tab Extensions và cài: **Quarto** (của Posit) và **Vietnamese Language Pack**.

---

## Cấu trúc thư mục

```
aclab-plus/
├── _quarto.yml              # Config chính: menu, theme, metadata
├── index.qmd                # Trang chủ
├── styles.css               # CSS tùy chỉnh (brand color, typography)
├── about/
│   ├── index.qmd            # Sứ mệnh và định vị
│   └── ftu.qmd              # Quan hệ với FTU
├── people/
│   ├── index.qmd            # Trang Thành viên (grid)
│   └── do-ngoc-kien.qmd     # Bio TS. Đỗ Ngọc Kiên (mẫu)
├── research/
│   ├── index.qmd            # Tổng quan nghiên cứu
│   ├── themes.qmd           # Ba lĩnh vực nghiên cứu
│   ├── working-papers.qmd   # Working Paper Series
│   └── publications.qmd     # Danh mục ấn phẩm
├── news/
│   ├── index.qmd            # Trang Tin tức (listing)
│   └── posts/
│       └── 2026-05-29-tai-khoi-dong.qmd  # Bài tin đầu tiên
├── join.qmd                 # Trang Tham gia (tuyển dụng)
├── contact.qmd              # Liên hệ
├── images/                  # Ảnh logo, ảnh chân dung
│   └── people/
├── files/                   # PDF (CV, working paper, templates)
├── README.md                # File này
└── .gitignore               # Loại trừ file khi commit Git
```

---

## Workflow soạn thảo

### Sửa một trang đã có

1. Mở file `.qmd` bằng VS Code hoặc bất kỳ text editor nào (Notepad cũng được).
2. Sửa nội dung (theo cú pháp Markdown — xem [Cheatsheet Markdown](https://www.markdownguide.org/cheat-sheet/)).
3. Lưu file.
4. Preview cục bộ (xem mục dưới).

### Thêm thành viên mới

1. Vào thư mục `people/`.
2. Sao chép file `do-ngoc-kien.qmd` thành file mới (đặt tên theo họ tên không dấu, ví dụ `nguyen-huong-giang.qmd`).
3. Sửa các trường trong block YAML đầu file (giữa `---` `---`):

```yaml
---
title: "ThS. Nguyễn Hương Giang"
subtitle: "Affiliate Fellow · Trường ABC"
image: ../images/people/nguyen-huong-giang.jpg
order: 5
about:
  template: trestles
  links:
    - icon: envelope
      text: Email
      href: mailto:giang.nguyen@aclab.plus
---
```

4. Sửa phần nội dung phía dưới (bio, học vấn, lĩnh vực nghiên cứu).
5. Tải ảnh chân dung lên `images/people/`.
6. Lưu — thành viên mới sẽ tự động xuất hiện ở trang `/people/`.

### Đăng bài tin tức mới

1. Vào `news/posts/`.
2. Tạo file mới theo định dạng: `YYYY-MM-DD-slug-bai.qmd` (ví dụ `2026-06-15-seminar-thuc-nghiem.qmd`).
3. Mẫu nội dung:

```markdown
---
title: "Tiêu đề bài"
description: "Mô tả ngắn 1-2 dòng — hiển thị trong listing"
date: "2026-06-15"
author: "AcLab+"
categories: [Seminar, Đào tạo]
image: "../../images/news/seminar-2026-06.jpg"
---

Nội dung bài viết tại đây. Dùng Markdown cú pháp:

## Heading mức 2

Đoạn văn bản thường. **In đậm** với `**...**`. *In nghiêng* với `*...*`.

- Bullet list
- Bullet thứ hai

1. Numbered list
2. Numbered thứ hai

[Link nội bộ](../../research/index.qmd)
[Link ngoài](https://example.com)
```

4. Lưu — bài sẽ tự động xuất hiện ở trang chủ (3 bài mới nhất) và trang `/news/`.

### Thêm working paper mới

1. Vào `research/working-papers.qmd`.
2. Thêm bullet vào mục "Working papers gần nhất" theo định dạng:

```markdown
- **ACLP WPS 2026/001** — *Tên working paper*. Tác giả 1, Tác giả 2. *Tháng/Năm*. [PDF](../files/aclp-wps-2026-001.pdf) · [DOI](https://doi.org/10.5281/zenodo.XXXXXXX)
```

3. Tải file PDF lên `files/`.

---

## Preview cục bộ

Mở Terminal trong thư mục `aclab-plus/` và chạy:

```bash
quarto preview
```

Quarto sẽ:
1. Build trang web.
2. Mở browser tự động ở URL `http://localhost:7777` (hoặc tương tự).
3. Cập nhật trang tự động mỗi khi anh lưu một file `.qmd`.

Bấm `Ctrl+C` trong Terminal để dừng.

---

## Triển khai lên hosting

### Phương án A — Cloudflare Pages (khuyến nghị, miễn phí)

1. Đăng ký tài khoản tại [pages.cloudflare.com](https://pages.cloudflare.com).
2. Đẩy mã nguồn lên một repository GitHub (xem mục Git phía dưới).
3. Trên Cloudflare Pages, bấm "Create a project" → "Connect to Git" → chọn repository.
4. Cấu hình build:
   - Framework preset: **None**
   - Build command: `quarto render`
   - Build output directory: `_site`
5. Bấm "Save and Deploy".
6. Sau 2–3 phút, trang có sẵn ở URL `aclab-plus.pages.dev`.
7. Trỏ tên miền `aclab.plus` về Cloudflare Pages: vào Settings → Custom Domains → "Set up a custom domain" → nhập `aclab.plus`.

### Phương án B — Netlify

Tương tự Cloudflare Pages, với cấu hình build:
- Build command: `quarto render`
- Publish directory: `_site`

### Phương án C — Self-hosted

Chạy `quarto render` để tạo thư mục `_site/`, sau đó upload toàn bộ thư mục đó qua FTP lên web hosting.

### Đẩy code lên GitHub

```bash
cd aclab-plus
git init
git add .
git commit -m "Initial commit"
git branch -M main
# Tạo repository "aclab-plus" trên github.com/aclab-plus trước
git remote add origin https://github.com/aclab-plus/aclab-plus.git
git push -u origin main
```

Sau lần setup đầu, để cập nhật trang sau khi sửa nội dung:

```bash
git add .
git commit -m "Mô tả ngắn việc đã làm"
git push
```

Cloudflare Pages / Netlify sẽ tự động build lại trang trong 2–3 phút.

---

## Sửa nội dung không cần biết kỹ thuật

Đối với người không biết Git/CLI nhưng cần sửa nội dung, có hai cách:

### Cách 1: Sửa trực tiếp trên GitHub

1. Truy cập repository tại `github.com/aclab-plus/aclab-plus`.
2. Tìm file cần sửa, bấm icon bút chì.
3. Sửa nội dung trong giao diện web.
4. Bấm "Commit changes" ở dưới.
5. Cloudflare tự build lại trang trong 2–3 phút.

### Cách 2: Dùng Forestry / TinaCMS (CMS overlay)

Có thể cài CMS giao diện đồ họa lên trên Quarto/GitHub. Đây là việc setup nâng cao, làm sau khi đã ổn định cấu trúc.

---

## Các thao tác thường gặp

### Đổi font

Mở `_quarto.yml`, tìm khối `format: html:` và sửa `mainfont`. Font phải có sẵn trên hệ thống hoặc là Google Font (cài qua thẻ `<link>` trong template).

### Đổi hệ màu

Mở `styles.css`, tìm khối `:root` ở đầu file, sửa các biến `--aclab-navy`, `--aclab-accent`, v.v.

### Đổi menu

Mở `_quarto.yml`, sửa khối `navbar:`. Cú pháp Quarto navigation: [tài liệu chính thức](https://quarto.org/docs/websites/website-navigation.html).

### Thêm trang mới

1. Tạo file `.qmd` ở vị trí phù hợp trong cấu trúc thư mục.
2. Thêm YAML header tối thiểu:

```yaml
---
title: "Tiêu đề trang"
---

Nội dung trang.
```

3. (Tùy chọn) Thêm vào menu trong `_quarto.yml`.

---

## Sự cố thường gặp

### `quarto: command not found`

Quarto chưa được cài hoặc chưa nằm trong PATH. Cài lại theo [hướng dẫn chính thức](https://quarto.org/docs/get-started/).

### Lỗi font tiếng Việt trong PDF

Cần cài font hỗ trợ tiếng Việt trên hệ thống (mặc định DejaVu Serif, Liberation Serif không đủ). Thêm vào YAML header của bài:

```yaml
format:
  pdf:
    pdf-engine: xelatex
    mainfont: "Source Sans Pro"
```

### Trang không hiện ảnh sau deploy

Đường dẫn ảnh sai. Quarto dùng đường dẫn tương đối từ file `.qmd`. Ảnh ở `images/people/abc.jpg` được tham chiếu là `../images/people/abc.jpg` từ file trong `people/`.

### Build fail trên Cloudflare Pages

Vào Cloudflare Pages → tab Deployments → bấm vào deployment fail → xem log. Lỗi thường là:
- Lỗi cú pháp YAML (thiếu dấu `:`, sai thụt lề).
- File ảnh không tồn tại.
- Tên file có ký tự đặc biệt.

---

## Tài liệu tham khảo

- [Quarto official documentation](https://quarto.org/docs/guide/)
- [Quarto Websites guide](https://quarto.org/docs/websites/)
- [Markdown Cheatsheet](https://www.markdownguide.org/cheat-sheet/)
- [Git basic tutorial](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

---

## Liên hệ kỹ thuật

Mọi vướng mắc về setup hoặc triển khai trang, gửi tới `info@aclab.plus` với tiêu đề "Web technical issue".
