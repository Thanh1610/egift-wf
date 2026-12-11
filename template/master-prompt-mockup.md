# Master Prompt mockup bình

Dùng cho ảnh tổng quan hai bình đặt cạnh nhau. Điền 7 biến theo concept đã chọn và truyền ảnh phôi làm image_reference nếu có.

    Keep the exact tumbler shape, proportions, and lid from the reference image, removing any dimension lines and captions.
    Commercial product lifestyle photography of two insulated tumblers standing side by side ({{VIEW_MODE}}), using the exact tumbler shape, proportions, and lid of {{TUMBLER_SPEC}}. Both tumblers feature a {{SURFACE_FINISH}} finish wrapped seamlessly with a {{CONCEPT_STYLE}} design. Left tumbler: {{LEFT_DESIGN}}. Right tumbler: {{RIGHT_DESIGN}}. Place them on {{SCENE_SETTING}}. Same scale and floor plane, coherent lighting, reflections and contact shadows, crisp printed details, shallow depth of field, high-end e-commerce photography. Render both products inside the described environment as one coherent scene, with matching perspective, reflected light, and contact shadows. Keep both products fully visible. Reproduce supplied wording and accents exactly.

Bỏ câu đầu nếu không truyền ảnh tham chiếu. Cấu trúc này luôn yêu cầu hai bình, phù hợp ảnh tổng quan hoặc bộ đôi. Khi tạo một ảnh chỉ có một bình, dùng mẫu bên dưới và chỉ truyền thiết kế của mặt cần thấy. Nếu có file in đã chốt, dùng ảnh ghép từ chính file đó làm tham chiếu artwork. Sinh toàn cảnh gồm bình và bối cảnh trong cùng ảnh render, không sinh nền riêng rồi ghép bình. Nếu cần QR, gắn mã thật sau khi sinh ảnh.

## Master Prompt ảnh một bình

    Keep the exact tumbler shape and lid from the reference image. Remove reference dimension lines or captions only. Preserve all printed artwork and wording.
    Commercial product lifestyle photography of one insulated tumbler ({{VIEW_MODE}}), using the exact tumbler shape, proportions, and lid of {{TUMBLER_SPEC}}. The tumbler features a {{SURFACE_FINISH}} finish wrapped seamlessly with a {{CONCEPT_STYLE}} design. Visible design: {{VISIBLE_DESIGN}}. Placed on {{SCENE_SETTING}}, soft natural studio lighting, shallow depth of field, crisp printed details, realistic matte/satin texture, clean high-end e-commerce aesthetic, 8k. Render the tumbler within the environment as one coherent scene, with matching reflections and contact shadow. Keep the lid and foot fully visible.

Dùng VISIBLE_DESIGN bằng LEFT_DESIGN cho mặt trước hoặc RIGHT_DESIGN cho mặt sau. Chọn SCENE_SETTING riêng cho từng ảnh.

## Năm cấu hình mẫu

Giá trị chung cho các ví dụ này

    VIEW_MODE = front and back view of the same tumbler
    TUMBLER_SPEC = 20 oz straight skinny tumbler with clear sliding lid

### Thư pháp

    SURFACE_FINISH = matte warm rice-paper cream
    CONCEPT_STYLE = traditional Vietnamese ink-wash calligraphy, calligraphy dominates the front
    LEFT_DESIGN = exact brush lettering 'Tự Tại', stacked vertically, small vermilion geometric seal and misty blue-gray river mountains with a boat
    RIGHT_DESIGN = exact small cursive name 'Thu Phương' above a continuous river, pine branch and misty mountains, retain a subtle place for a real QR if needed
    SCENE_SETTING = a light oak desk with soft morning window shadows and a blurred white ceramic vase

### Chân dung

    SURFACE_FINISH = matte warm ivory
    CONCEPT_STYLE = realistic colored-pencil artisan portrait with natural human proportions
    LEFT_DESIGN = supplied portrait of [person], preserve likeness, [clothing], exact small name '[NAME]'
    RIGHT_DESIGN = connected illustration of [craft objects or location] along a coherent shelf or landscape, exact short quote '[QUOTE]' if provided
    SCENE_SETTING = a warm artisan studio with an oak worktop and clay objects blurred in the distance

### Nhân vật

    SURFACE_FINISH = smooth matte pastel
    CONCEPT_STYLE = [chibi, flat editorial cartoon, or mascot], playful expressive silhouette
    LEFT_DESIGN = [character] doing [action] with [prop], exact caption '[TEXT]'
    RIGHT_DESIGN = a continuous environment showing where the character goes next, extending the front's path, colors and motifs
    SCENE_SETTING = a light tabletop by a sunny window, coordinated pastel accents kept away from the product

### Biểu tượng

    SURFACE_FINISH = satin [ground color]
    CONCEPT_STYLE = refined symbolic design, one prominent emblem and simple typography
    LEFT_DESIGN = large [emblem] in [accent color], exact compact phrase '[TEXT]'
    RIGHT_DESIGN = a slender continuous motif derived from the emblem, extending around the back without a plain band, optional name '[NAME]'
    SCENE_SETTING = a restrained stone plinth with soft sidelight to reveal satin texture

### Minh họa

    SURFACE_FINISH = matte [ground color]
    CONCEPT_STYLE = [screenprint, watercolor, flat graphic, or woodblock-inspired panoramic illustration]
    LEFT_DESIGN = [main scene with foreground, midground and recognizable visual anchor], no text unless supplied
    RIGHT_DESIGN = continuation of the same scene using [river, branch, pathway or other connecting motif], consistent horizon, palette and scale
    SCENE_SETTING = a neutral tabletop with a subtle background detail tied to the illustration

## Phạm vi thử

Ảnh hai bình Tự Tại là bản kiểm cách Master Prompt tạo bối cảnh, thể hiện dáng phôi và phân biệt hai mặt. Năm ảnh artwork phẳng là bản thử ngôn ngữ tạo hình cho từng nhóm. Quy trình in vẫn cần dựng file trải phẳng, kiểm Seamless Wrap và ghép mockup từ đúng file in đã đạt.

## Yêu cầu bắt buộc khi render

Dùng ImageGen và ảnh phôi đã chiếu từ đúng PNG qua lượt kiểm file in. Chạy một lần render toàn cảnh cho mỗi ảnh. Với Style 1, đưa cùng bảng màu nắp gập và toàn vành đáy đã phối theo nền artwork vào TUMBLER_SPEC và giữ phối màu đó xuyên cả ba cảnh. Giữ hình học và chất liệu phần cứng như bản tham chiếu.
