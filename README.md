# GAMEHAIVL - Truckers of Europe 3 GitHub Pages

Bộ code tĩnh tối ưu cho GitHub Pages, chuyển từ HTML WordPress gốc của bài viết **Tải Hack Truckers of Europe 3 (Mod Vô Hạn Tiền, Max Level) V0.7.64**.

## File chính

- `index.html`: trang chính chạy ngay ở root repo.
- `truckers-of-europe-3/index.html`: URL dạng thư mục giống slug bài viết.
- `404.html`: trang lỗi cho GitHub Pages.
- `.nojekyll`: tránh GitHub Pages xử lý sai file.
- `robots.txt`, `sitemap.xml`: hỗ trợ crawl cơ bản.

## Cách deploy

1. Giải nén ZIP.
2. Upload toàn bộ file bên trong thư mục này lên root repository.
3. Vào `Settings > Pages`.
4. Chọn `Deploy from branch`, branch `main`, folder `/root`.
5. Lưu lại và mở URL GitHub Pages.

## Tối ưu đã làm

- Loại bỏ WordPress/PHP/jQuery/Flatsome/wpDiscuz.
- CSS và JS nhúng trực tiếp trong HTML để hạn chế lỗi load asset.
- Giữ meta SEO, Open Graph, Twitter Card.
- Bổ sung Schema `Article`, `SoftwareApplication`, `FAQPage`, `BreadcrumbList`, `Organization`.
- Ảnh dùng URL tuyệt đối từ `gamehaivl.com`, có fallback khi lỗi ảnh.
- Responsive mobile, mục lục, sidebar game liên quan.
