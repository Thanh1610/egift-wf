# Hướng dẫn agent eGift

- Với mọi thiết kế mới, đọc [quy trình chung](docs/quy-trinh.md) và đúng skill [Style 1](.agents/skills/cup-wrap-style-1/SKILL.md) hoặc [Style 2](.agents/skills/cup-wrap-style-2/SKILL.md) trước khi tạo ảnh. Dùng đường dẫn tương đối từ gốc dự án.
- **Artwork ban đầu và mockup phải sinh bằng ImageGen. Tuyệt đối không dùng Python để vẽ artwork.** Nếu phiên này thiếu ImageGen, báo rõ phần nào đang bị chặn và tiếp tục những bước có thể làm từ ảnh đã có. Không thay nguồn sinh ảnh bằng Python, SVG tự vẽ hoặc ảnh tổng hợp bằng mã.
- Thực hiện hai lượt kiểm độc lập theo thứ tự. File in 360° phải đạt trước khi render mockup. Mockup phải đạt sau hậu kỳ trước khi xuất bộ. Dùng đúng tệp sẽ giao để kiểm, giữ bản thử nếu thiếu công cụ kiểm độc lập hoặc còn lỗi.
- Style 1 phải phối **cả nắp lẫn vành đáy nhìn thấy** cùng tông nền artwork trong cả ba mockup, trừ khi đơn chỉ định màu khác. Giữ hình học phôi và chất liệu.
- Bàn giao một PNG in và ba PNG mockup vào `images/output/<style>/YYYY-MM-DD-ten-bo/`. Dùng `images/test/` cho dữ liệu thử. Chỉ dọn test của đúng bộ đang làm sau khi xác minh bộ đã xuất.
