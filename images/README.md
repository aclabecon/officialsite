# Thư mục ảnh

Đặt các file ảnh dùng trên website vào đây.

## Cấu trúc khuyến nghị

```
images/
├── logo.svg              # Logo chính (sử dụng trong navbar)
├── favicon.svg           # Favicon (icon nhỏ trên tab browser)
├── people/               # Ảnh chân dung thành viên
│   ├── do-ngoc-kien.jpg
│   └── ...
└── news/                 # Ảnh minh họa cho bài tin tức
    ├── relaunch-2026.jpg
    └── ...
```

## Quy chuẩn ảnh

- **Logo:** SVG (vector), nền trong suốt.
- **Favicon:** SVG hoặc PNG 32×32.
- **Ảnh chân dung:** JPG vuông 600×600, nền trung tính.
- **Ảnh bài tin:** JPG ngang 1200×630 (chuẩn Open Graph cho mạng xã hội).

## Tối ưu kích thước

Sau khi thêm ảnh, nén lại để giảm kích thước file (dưới 200KB cho mỗi ảnh):

- Web: [tinypng.com](https://tinypng.com) — kéo thả file, tải về phiên bản đã nén.
- Hoặc dùng plugin VS Code "Image Optimizer".
