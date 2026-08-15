---
name: tao-tai-san-nhan-vat
description: Tạo Character Master Asset nhất quán cho phim AI hoặc microdrama, khóa danh tính khuôn mặt, tóc, tỷ lệ cơ thể, trang phục, giày và phụ kiện qua nhiều góc nhìn. Dùng khi người dùng yêu cầu tạo tài sản nhân vật, character reference sheet, identity master, ảnh tham chiếu nhân vật nhiều góc, hoặc cần giảm identity drift cho quy trình image-to-video/reference-to-video.
---

# Tạo tài sản nhân vật

## Quy trình

1. Đọc toàn bộ [quy chuẩn Character Asset System](references/character-asset-system.md) trước khi soạn kết quả.
2. Thu thập hoặc suy luận hợp lý các khóa nhận dạng: khuôn mặt, tuổi, tóc, da, vóc dáng, tỷ lệ cơ thể, trang phục, giày, phụ kiện cố định và đặc điểm phân biệt.
3. Tách danh tính cố định khỏi cảm xúc, hành động, blocking, máy quay, ánh sáng và bối cảnh của từng shot.
4. Tạo một sheet mặc định gồm bốn view của cùng một người: chân dung đầu-vai, toàn thân chính diện, toàn thân 3/4 và toàn thân nghiêng 90 độ. Chỉ thêm view sau lưng khi thực sự cần.
5. Dùng biểu cảm trung tính, tư thế tham chiếu sản xuất, nền studio xám sáng trung tính, ánh sáng mềm đều và phối cảnh ít méo.
6. Trả kết quả theo đúng ba phần: `CHARACTER SPEC`, `CHARACTER MASTER PROMPT`, `QUALITY CHECKLIST`.

## Ràng buộc bắt buộc

- Giữ đúng một người trong mọi view; khóa tuyệt đối khuôn mặt, tóc, tuổi, da, vóc dáng, trang phục, giày và phụ kiện.
- Không gắn cảm xúc hoặc hành động của scene vào Character Master.
- Không dùng pose thời trang, pose hành động, vật thể che cơ thể, crop đầu/chân, chữ hoặc watermark.
- Ưu tiên độ rõ danh tính hơn vẻ đẹp điện ảnh.
- Nếu thiếu thông tin không trọng yếu, tự chọn phương án đơn giản, dễ tái tạo và ghi rõ trong `CHARACTER SPEC`.
- Nếu bất kỳ view nào lệch danh tính, coi asset chưa đạt chuẩn production và nêu mục cần tạo lại.

## Tài liệu chi tiết

Đọc file tham chiếu để dùng đầy đủ template prompt, quy tắc camera, costume, ánh sáng, background, input mẫu, điều kiện tạo asset mới và checklist kiểm tra.
