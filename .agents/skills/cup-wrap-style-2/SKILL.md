---
name: cup-wrap-style-2
description: Tạo bằng ImageGen file in Seamless Wrap 360° phủ thân bình skinny Style 2 và ba mockup từ chính PNG đã duyệt.
---

# Cup Wrap Style 2

**Bắt đầu bằng ImageGen cho mọi artwork mới. Tuyệt đối không dùng Python để vẽ.** Python chỉ xử lý kỹ thuật trên ảnh có sẵn, gồm xuất khổ, chiếu texture và tạo ảnh kiểm. Nếu thiếu ImageGen, báo bước bị chặn. Đọc [quy trình bắt buộc](../../../docs/quy-trinh.md) trước khi làm.

## File in

- Dùng [phôi studio Style 2](../../../images/anh-phoi-mau/style2-phoi-studio.png), giữ nắp, tỷ lệ thân và đáy. Ưu tiên khổ người dùng chốt hoặc khuôn nhà cung cấp. Có [khuôn 26,5 × 15,5 cm](../../../template/style2/style2-265x155mm-300ppi.png), **3130 × 1831 px ở 300 ppi**. Khổ thử theo vùng phủ cũ **23,15 × 20,15 cm** (2735 × 2380 px) dùng khi đã xác nhận yêu cầu. Khi chỉ có hình, nêu mức xác minh của số đo, và hỏi trước nếu cần đổi khổ hay phạm vi phủ đã chốt.
- Dàn trước và sau cùng lúc. Cho họa tiết của mặt sau ăn tiếp vào mặt chính, đi tự nhiên qua đường nối. Dàn lại, cắt có chủ ý hoặc thu phóng đồng đều nếu cần. Khi chỉ ghép/hậu kỳ, dùng PNG đã duyệt và tôn trọng yêu cầu giữ pixel nguồn.

## Kiểm 360°, mockup và bàn giao

- Chạy lượt kiểm file in theo quy trình chung. Dịch vòng nửa chiều rộng PNG, soi crop 100% toàn đường nối, xác nhận dải họa tiết mặt sau, hai vùng chuyển mặt và góc chính diện đường nối trên phôi. Agent độc lập xác nhận bằng chứng từ đúng PNG. Chỉ render mockup khi lượt này đạt.
- Dùng [Master Prompt](../../../template/master-prompt-mockup.md) và ImageGen để dựng ba cảnh từ PNG đã chiếu, giữ nắp và chân phôi Style 2. Dùng chiều ngang theo góc quanh thân và độ phủ sát nắp xuống mép đáy. Hậu kỳ hai góc dưới nắp, hông và mép chân, kiểm không hở và không kéo giãn. Nếu nguồn thiếu vùng phủ, sửa file in rồi chạy lại lượt kiểm file in.
- Chạy lượt kiểm mockup độc lập sau hậu kỳ. Sau khi cả hai lượt đạt, xuất đúng bốn PNG vào `images/output/style2/` và dọn test của bộ theo quy trình chung.
