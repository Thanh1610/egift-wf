# eGift Workflow

Workspace tạo file in Seamless Wrap 360° và mockup bình giữ nhiệt bằng ImageGen trong Codex.

## Bắt đầu

Mở thư mục gốc trong Codex trên máy hoặc phiên có ImageGen và công cụ giao lượt kiểm cho agent độc lập. Gọi `$cup-wrap-style-1` cho bình thân thuôn hoặc `$cup-wrap-style-2` cho bình skinny, kèm chủ đề, chữ, ảnh và QR nếu có. Khi chuyển máy, sao chép cả thư mục ẩn `.agents` để phiên mới đọc được hai skill và mở lại từ gốc dự án.

- [Quy tắc bắt buộc cho agent](AGENTS.md)
- [Quy trình tạo ảnh, kiểm 360° và bàn giao](docs/quy-trinh.md)
- [Style 1](.agents/skills/cup-wrap-style-1/SKILL.md) · [Style 2](.agents/skills/cup-wrap-style-2/SKILL.md)

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| `.agents/skills/` | Skill cho từng phôi |
| `docs/` | Quy trình và tiêu chí duyệt |
| `template/` | Khuôn in theo style và Master Prompt dùng chung |
| `images/anh-phoi-mau/` | Ảnh phôi gốc để chiếu artwork |
| `images/test/` | Artwork trung gian và bằng chứng kiểm theo bộ |
| `images/output/style1/`, `images/output/style2/` | Bộ đã xuất theo ngày và tên |

Dòng PNG in của Style 1 theo chuẩn Printway **3130 × 1831 px, 300 ppi**. Với Style 2, dùng khổ đã chốt trong đơn và xác minh vùng phủ trước khi dựng.
