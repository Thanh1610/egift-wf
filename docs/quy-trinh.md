# Quy trình eGift dùng chung

## 1. Tạo artwork bằng ImageGen

- Xác định phôi, khổ, chủ đề và nội dung người dùng. Dàn cả hai mặt trong một bản trải với một họa tiết nhận ra được chạy qua đường nối và liên kết hai mặt. Ưu tiên đặt chữ và hình chính trong vùng an toàn.
- **Bước sáng tác đầu tiên của mọi mẫu mới phải gọi ImageGen.** Dùng ImageGen có tham chiếu khi cần vẽ lại họa tiết qua mối nối. Dùng chính PNG đã duyệt nếu yêu cầu chỉ ghép hoặc hậu kỳ. Nếu ImageGen chưa có hoặc lỗi, thử lại khi có thể và báo phần đang bị chặn.
- Python/Pillow chỉ dùng để đọc metadata, đổi cỡ đồng tỉ lệ hoặc cắt ảnh, xuất 300 ppi, ghép pixel ảnh có sẵn, dịch vòng, tạo crop kiểm, chiếu texture lên ảnh phôi, hoặc quét QR. Artwork, hoa văn, chữ nghệ thuật, ảnh nền và mockup phải lấy từ ImageGen hoặc nguồn ảnh người dùng đã cung cấp đúng cho công đoạn đó. Chữ và QR thật có thể được gắn chính xác bằng công cụ dàn chữ hoặc tạo mã, theo nội dung người dùng.

## 2. Agent độc lập kiểm file in 360°

1. Mở và đọc **chính PNG sẽ giao**. Kiểm định dạng, khổ, 300 ppi, vùng an toàn, chữ, QR nếu có, phủ nền tới phạm vi in và tắt layer hướng dẫn. Với file khuôn trắng, chỉ kiểm thông số và phạm vi khuôn.
2. Từ PNG vừa xuất, ghép nửa phải trước nửa trái bằng dịch vòng ngang nửa chiều rộng. Xem toàn ảnh ở cả bản gốc và bản dịch vòng. Tạo các crop 100% chứa đủ chi tiết hai bên đường ghép, phủ kín chiều cao từ mép trên tới mép dưới. Giữ đúng chiều hai mép, kiểm đường cắt trên khuôn nếu lệch biên canvas.
3. Lần theo nét, cành, lá, gợn nước hoặc họa tiết nhận ra được đi xuyên mối nối. So vị trí, hướng, độ dày, màu và sắc độ. Kiểm vệt dọc sáng/tối, gãy nét, lặp gương, bóng chồng và dải nền trống che chỗ đứt. Hai cột pixel trùng màu chỉ là dữ kiện bổ trợ. Thiếu họa tiết chạy xuyên mối nối thì trượt.
4. Kiểm đường chuyển mặt trước–mặt sau ở giữa bản trải gốc. Chiếu **cùng PNG** lên phôi đã duyệt, xem mặt trước, mặt sau và góc hướng chính diện vào mối nối. So chi tiết đi qua cả hai vùng chuyển trên thân và kiểm tỷ lệ. Ảnh render sinh lại không dùng làm bằng chứng nối.
5. Agent kiểm độc lập phải mở PNG và các ảnh kiểm trên, ghi tên tệp và phiên bản (hoặc SHA-256), vùng đã xem, tên họa tiết đã lần qua từng vùng, vị trí lỗi nếu có và kết luận **Đạt/Chưa đạt**. Thiếu bằng chứng hoặc thiếu agent thì bộ vẫn ở trạng thái thử. Nếu trượt, sửa artwork và xuất lại PNG, tái tạo toàn bộ ảnh kiểm từ bản mới rồi giao kiểm lại. Chỉ chuyển sang render khi lượt này đạt.

## 3. Dựng và kiểm mockup sau hậu kỳ

- Đọc [Master Prompt](../template/master-prompt-mockup.md), điền biến cho mỗi cảnh và gửi **bản chiếu từ PNG đã đạt** làm tham chiếu cho ImageGen. Sinh cả bình và bối cảnh trong cùng ảnh, ba bối cảnh riêng. Ảnh hai bình có mặt trước bên trái và mặt sau bên phải.
- **Style 1** lấy tông nền chính ở vùng ít họa tiết, hoặc màu do người dùng chỉ định. Phối nắp gập và toàn vành đáy nhìn thấy cùng tông đó trên bản tham chiếu và trong prompt của cả ba mockup. Giữ độ nhám của nắp, phản chiếu satin của đáy và hình học phôi. Artwork chỉ phủ phần thân in. Màu phần cứng trên mockup cần phân biệt với cấu hình sản xuất đã được xác nhận.
- Sau hậu kỳ, giao agent kiểm độc lập từng ảnh so với PNG và bản chiếu. Xem toàn cảnh và soi ở 100% hai góc dưới nắp, hông, chân và đường ghép có thể thấy. Kiểm dáng, tỷ lệ, vùng phủ, chữ/QR, màu nắp và vành đáy theo style, không có khe trắng, nét thừa, quầng hay viền nhô. Đối chiếu phối cảnh, ánh sáng và bóng tiếp xúc; quét QR nếu có. Ghi vị trí lỗi và kiểm lại ảnh đã sửa. Nếu sửa PNG in, chạy lại cả hai lượt.
- Chỉ gọi bộ hoàn thành khi cả hai lượt có kết quả Đạt. Khi người dùng yêu cầu dùng `/goal`, theo dõi cả hai lượt trong cùng một Goal.

## 4. Xuất và dọn test

- Lưu đúng một PNG in và ba PNG mockup trong `images/output/<style>/YYYY-MM-DD-ten-bo/`. Dùng ngày Việt Nam và tên viết thường không dấu. Dùng hậu tố phiên bản khi đã có bộ trùng tên.
- Bốn tên có cùng tiền tố `YYYY-MM-DD-ten-bo` và lần lượt kết thúc bằng `-file-in.png`, `-mockup-hai-binh.png`, `-mockup-mat-truoc.png`, `-mockup-mat-sau.png`.
- Giữ bằng chứng kiểm trong `images/test/YYYY-MM-DD-ten-bo/` trong lúc làm. Mở lại bốn tệp đã xuất, xác nhận đúng phiên bản vừa kiểm, sau đó dọn test và tệp trung gian của riêng bộ này, trừ khi người dùng muốn giữ bằng chứng. Báo kết quả hai lượt và khổ in trong bàn giao.
