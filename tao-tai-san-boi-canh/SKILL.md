---
name: tao-tai-san-boi-canh
description: Tạo Environment Master Asset nhất quán cho phim AI hoặc microdrama, khóa kiến trúc, bố cục nội thất, cửa ra vào, cửa sổ, lối di chuyển, vùng không gian và hướng sáng. Dùng khi người dùng yêu cầu tạo tài sản bối cảnh, environment reference, world master, sơ đồ zone cho blocking, hoặc cần giảm lỗi đồ vật dịch chuyển và teleport giữa các shot.
---

# Tạo tài sản bối cảnh

## Quy trình

1. Đọc toàn bộ [quy chuẩn Environment Asset System](references/environment-asset-system.md) trước khi soạn kết quả.
2. Xác định loại không gian, kiến trúc, vật liệu, đồ nội thất cố định, cửa, cửa sổ, lối đi, hướng sáng và các spatial anchor.
3. Tách world master khỏi nhân vật, cảm xúc, hành động và đạo cụ tạm thời của scene.
4. Tạo một wide master view ở tầm mắt với cảm giác ống kính 28–35mm, đường chân trời cân bằng và toàn bộ vùng hành động chính dễ đọc.
5. Chia không gian thành các zone ngắn, rõ và ổn định để tái sử dụng cho blocking và continuity.
6. Trả kết quả theo đúng năm phần: `ENVIRONMENT SPEC`, `ENVIRONMENT MASTER PROMPT`, `ENVIRONMENT ZONES`, `LIGHTING / AXIS NOTES`, `QUALITY CHECKLIST`.

## Ràng buộc bắt buộc

- Ưu tiên khả năng đọc không gian hơn vẻ đẹp điện ảnh.
- Không đưa người, thú cưng hoặc hành động truyện vào Environment Master.
- Không khóa đạo cụ cầm tay hoặc đạo cụ tạm thời vào bối cảnh.
- Giữ rõ kiến trúc, vị trí đồ nội thất, cửa, cửa sổ và lối di chuyển; tránh hình học bất khả thi, vật thể trùng lặp và méo phối cảnh mạnh.
- Chỉ tạo reverse/side supplementary view khi không gian lớn, nhiều phòng/cửa/tầng hoặc blocking phức tạp.
- Nếu không thể định nghĩa zone rõ ràng, coi asset chưa đạt chuẩn production và nêu mục cần tạo lại.

## Tài liệu chi tiết

Đọc file tham chiếu để dùng đầy đủ template prompt, hệ thống anchor/zone, quy tắc prop, camera, ánh sáng, input mẫu, điều kiện tạo asset mới và checklist kiểm tra.
