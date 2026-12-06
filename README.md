# lambda.github.io

Portfolio cá nhân của Bùi Minh Lâm – sinh viên CNTT năm 2 tìm vị trí thực tập Game Developer từ 01/2027.

## Công nghệ

HTML5 · CSS3 (custom properties, Grid, Flexbox) · JavaScript thuần – không framework, không build step.

## Chạy trên máy

```bash
# Clone về
git clone https://github.com/lambda/lambda.github.io.git
cd lambda.github.io

# Mở trực tiếp hoặc dùng live-server
npx live-server
```

Hoặc chỉ cần mở `index.html` trong trình duyệt.

## Cấu trúc

```
lambda.github.io/
├── index.html
├── cv.pdf                  ← đặt CV vào đây
└── assets/
    ├── css/style.css
    ├── js/main.js
    └── img/                ← ảnh chụp màn hình dự án
```

## Việc cần làm trước khi deploy

- [ ] Thay `your@email.com` trong `index.html` bằng email thật
- [ ] Thêm thông tin 2–3 dự án thật vào phần Projects
- [ ] Đặt file `cv.pdf` vào thư mục gốc
- [ ] Thêm LinkedIn nếu có
- [ ] Kiểm tra trên điện thoại

## Deploy

Repo này bật GitHub Pages ở nhánh `main`. Mỗi lần push là trang tự cập nhật.
