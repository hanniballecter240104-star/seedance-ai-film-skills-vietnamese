---
name: giu-lien-tuc-seedance
description: Lập prompt Seedance cho phim AI hoặc microdrama nhiều shot và nhiều cụm video nối tiếp, duy trì liên tục nhân vật, bối cảnh, đạo cụ, blocking, pose, gaze, screen direction, cảm xúc và hành động bằng handoff state/frame/pose. Dùng khi người dùng yêu cầu prompt Seedance 2.0 theo chuỗi, chia cảnh thành cluster 15 giây, nối clip, sửa continuity, chống teleport/reset hoặc quản lý trạng thái giữa các shot và cluster.
---

# Giữ liên tục phim Seedance

## Quy trình

1. Đọc toàn bộ [quy chuẩn Seedance Continuity System](references/seedance-continuity-system.md) trước khi lập prompt hoặc sửa continuity.
2. Ánh xạ Character Master, Environment Master, Prop Master và các zone bối cảnh; không tự trộn vai trò của từng asset.
3. Chia câu chuyện thành các cluster khoảng 15 giây, mặc định năm shot và mỗi shot chỉ có một action beat chính.
4. Quản lý hai cấp liên tục: giữa các shot trong cùng cluster và giữa các cluster nối tiếp.
5. Ghi trạng thái đầu/cuối của mỗi shot: vị trí, pose, facing, gaze, cảm xúc, hành động, tay cầm đạo cụ và screen direction.
6. Với cluster sau, kế thừa chính xác final handoff state của cluster trước; dùng handoff frame/pose khi cần và ưu tiên image reference để tối ưu chi phí.
7. Trả kết quả theo đúng năm phần: `ASSET MAPPING`, `ENVIRONMENT ZONES`, `CLUSTER STATUS`, `SEEDANCE PROMPT`, `FINAL HANDOFF STATE`.

## Ràng buộc bắt buộc

- Không cho nhân vật teleport, tự đổi hướng nhìn, đổi tay cầm đạo cụ, reset cảm xúc hoặc khởi động lại hành động sau cut.
- Mỗi shot phải bắt đầu từ trạng thái kết thúc hợp lý của shot trước.
- Giữ quy tắc 180 độ và screen direction trừ khi có chỉ dẫn chuyển trục rõ ràng.
- Duy trì logic cảm xúc theo từng bước; không nhảy trạng thái thiếu nguyên nhân nhìn thấy được.
- Mỗi cluster phải kết thúc bằng một trạng thái handoff cụ thể, có thể dùng làm đầu vào cho cluster kế tiếp.
- Khi đầu vào thiếu chi tiết không quyết định, tự chọn phương án production hợp lý và nêu rõ giả định.

## Tài liệu chi tiết

Đọc file tham chiếu để dùng đầy đủ cấu trúc prompt cho Cluster 01 và Cluster 02+, hệ thống handoff, quy tắc emotion/action/prop/blocking, công thức số shot, state format và input mẫu.
