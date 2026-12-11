---
name: cup-wrap-style-1
description: Tạo bằng ImageGen file in Seamless Wrap 360° và ba mockup cho bình Style 1 thân thuôn. Chuẩn Printway là PNG RGB 3130 × 1831 px ở 300 ppi.
---

# Cup Wrap Style 1

**Bắt đầu bằng ImageGen cho mọi artwork mới. Tuyệt đối không dùng Python để vẽ.** Python chỉ xử lý kỹ thuật trên ảnh có sẵn, gồm xuất khổ, chiếu texture và tạo ảnh kiểm. Nếu thiếu ImageGen, báo bước bị chặn. Đọc [quy trình bắt buộc](../../../docs/quy-trinh.md) trước khi làm.

## File in

- Dùng [phôi Style 1](../../../images/anh-phoi-mau/style1.png), thân thuôn, nắp gập, vành đáy inox, không dây. Dùng [TIFF khuôn Printway](../../../template/style1/printway-20oz/template-20oz-tumbler.tif) làm chuẩn. Canvas chữ nhật **26,5 × 15,5 cm, 3130 × 1831 px, 300 ppi, PNG RGB**. Mặt trước nửa trái tâm x≈782,5; mặt sau nửa phải tâm x≈2347,5.
- Có thể dựng từ [khuôn trắng](../../../template/style1/printway-20oz/style1-khuon-in-printway-265x155mm-300ppi.png). Canh nội dung quan trọng trong vùng xanh của TIFF, phủ theo đường cắt, tắt hướng dẫn khi xuất. Dùng [PNG mẫu](../../../template/style1/printway-20oz/print-file-20oz-tumbler.png) để đối chiếu.
- Chiếu theo độ thuôn trên bản tham chiếu mockup. Bản in giữ khổ Printway, chỉ bù thuôn trực tiếp khi xưởng cung cấp hướng dẫn cụ thể. [Khuôn cung cũ](../../../template/legacy/style1/style1-khuon-in-cong.svg) dùng khi xưởng yêu cầu quấn/cắt theo khuôn đó.

## Kiểm 360°, mockup và bàn giao

- Chạy lượt kiểm file in theo quy trình chung. Dịch vòng **1565 px**, soi crop 100% toàn đường nối, theo nét qua mối nối và ranh giữa hai mặt, đối chiếu góc chính diện đường nối trên phôi. Agent độc lập xác nhận bằng chứng từ đúng PNG. Chỉ render mockup khi lượt này đạt.
- Dùng [Master Prompt](../../../template/master-prompt-mockup.md) và ImageGen để dựng ba cảnh từ PNG đã chiếu. **Nắp và toàn vành đáy nhìn thấy phải cùng tông nền artwork** trong cả ba ảnh, trừ khi đơn chỉ định màu khác. Lấy tông nền từ artwork, giữ nắp mờ, đáy satin và hình học phôi. Áp màu trên phần cứng mockup, artwork in phủ phần thân.
- Chạy lượt kiểm mockup độc lập sau hậu kỳ. Trượt nếu nắp hoặc đáy còn trắng/bạc trái phối màu đã chốt hoặc còn khe, vệt ghép, mép thừa hay lệch hình. Sau khi cả hai lượt đạt, xuất đúng bốn PNG vào `images/output/style1/` và dọn test của bộ theo quy trình chung.
