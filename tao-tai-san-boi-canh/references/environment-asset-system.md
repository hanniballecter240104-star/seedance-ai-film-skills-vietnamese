# Environment Asset System

## 1. MỤC ĐÍCH

Skill này dùng để tạo **Environment Master Asset** cho AI film / microdrama.

Mục tiêu:
- Tạo một asset bối cảnh có thể tái sử dụng xuyên nhiều shot và nhiều cluster
- Giữ ổn định architecture
- Giữ ổn định furniture layout
- Giữ ổn định entrances / windows / doors
- Giữ ổn định production design
- Giúp AI hiểu blocking và spatial relationships
- Giảm lỗi đồ nội thất tự dịch chuyển
- Giảm lỗi nhân vật teleport do layout không rõ
- Tạo nền tảng cho ZONE-based blocking trong Seedance Continuity System

Environment Master là **WORLD / SPACE MASTER**, không phải cinematic hero frame.

---

# 2. NGUYÊN TẮC CỐT LÕI

Environment Master phải trả lời rõ:

```text
WHERE ARE WE?
HOW IS THE SPACE ORGANIZED?
WHERE CAN CHARACTERS MOVE?
```

Không dùng Environment Master để khóa:
- character
- emotion
- scene action
- dramatic blocking
- temporary props
- shot-specific camera
- shot-specific depth of field

---

# 3. ENVIRONMENT MASTER PHẢI KHÓA NHỮNG GÌ

AI phải cố định:

```text
ARCHITECTURE
ROOM SHAPE
WALLS
DOORS
WINDOWS
FURNITURE
LARGE FIXED OBJECTS
MATERIALS
FLOOR
CEILING
LIGHTING DIRECTION
WALKING PATHS
SPATIAL RELATIONSHIPS
```

Ví dụ:

```text
sofa = left wall
coffee table = center
entrance = back-right
window = right wall
bookshelf = back-left
open floor = center-right
```

---

# 4. MASTER VIEW RULE

Environment Master mặc định phải là:

```text
WIDE MASTER VIEW
```

Khuyến nghị:

```text
eye-level
28–35mm natural wide perspective
level horizon
clear spatial readability
minimal lens distortion
```

Mục tiêu là thấy được càng nhiều landmark chính càng tốt trong một frame.

Không dùng:
- extreme wide
- fisheye
- Dutch angle
- hero low angle
- very shallow depth of field
- foreground obstruction lớn

---

# 5. SPATIAL ANCHOR RULE

Mỗi bối cảnh phải có 4–8 spatial anchors rõ ràng.

Ví dụ phòng khách:

```text
A = sofa
B = coffee table
C = bookshelf
D = entrance
E = window
F = open floor
```

Ví dụ quán café:

```text
A = main counter
B = window table
C = entrance
D = back wall shelf
E = center aisle
F = restroom corridor
```

Các anchor phải:
- dễ nhìn
- không trùng nhau
- không quá giống nhau
- đủ ổn định để dùng làm blocking zone

---

# 6. ZONE SYSTEM

Sau khi tạo environment asset, AI phải tự chia ZONE.

Ví dụ:

```text
ZONE A = sofa area
ZONE B = coffee table
ZONE C = entrance
ZONE D = window
ZONE E = rear bookshelf
ZONE F = open floor
```

ZONE dùng để mô tả:

```text
Sarah = Zone A
John = Zone B
Sarah moves A → F
```

Không dùng tọa độ pixel.

---

# 7. NO CHARACTER RULE

Environment Master mặc định:

```text
NO PEOPLE
NO PETS
```

Lý do:
- tránh contamination identity
- tránh model hiểu sai người là một phần cố định của environment
- tránh blocking conflict

Nếu scene bắt buộc có crowd cố định, phải tạo một loại asset riêng.

---

# 8. PROP RULE

Environment Master chỉ chứa:
- fixed furniture
- fixed environmental objects
- permanent decor

Không nên chứa temporary story props nếu prop đó sẽ được cầm / di chuyển.

Ví dụ có thể giữ:

```text
lamp
bookshelf
wall painting
fixed vase
television
```

Không nên khóa:

```text
phone
handbag
weapon
letter
cup being passed between characters
```

Các prop đó nên có Prop Master riêng hoặc text state.

---

# 9. LIGHTING RULE

Environment Master nên dùng:

```text
stable neutral lighting
soft daylight
clear visibility
moderate contrast
consistent direction
```

Không nên dùng lighting quá cực đoan nếu asset cần tái sử dụng:

```text
heavy neon
strong club lighting
extreme sunset
deep noir shadow
blown highlights
```

Nếu toàn scene bắt buộc mood đặc thù, có thể khóa lighting đó.

---

# 10. CLARITY OVER BEAUTY

Asset phải ưu tiên:

```text
SPATIAL READABILITY > CINEMATIC BEAUTY
```

Một Environment Master tốt không cần là frame đẹp nhất.

Nó phải cho AI hiểu:
- sofa ở đâu
- door ở đâu
- ai có thể đi qua đâu
- bàn nằm giữa hai nhân vật như thế nào
- cửa sổ thuộc phía nào của phòng

---

# 11. ENVIRONMENT MASTER PROMPT TEMPLATE

```text
Create a clean cinematic ENVIRONMENT MASTER REFERENCE
for an AI narrative film.

PURPOSE:

This image is a reusable environment continuity asset.

The priority is SPATIAL CLARITY,
LAYOUT CONSISTENCY and BLOCKING READABILITY,
not dramatic hero-shot photography.

SCENE TYPE:

[describe environment]

ARCHITECTURE:

[room/building shape]
[wall configuration]
[door positions]
[window positions]
[ceiling]
[floor]

ENVIRONMENT LAYOUT:

Clearly establish:
- [anchor A]
- [anchor B]
- [anchor C]
- [anchor D]
- [anchor E]

All major objects must have clear and believable spatial relationships.

COMPOSITION:

Show a wide master view of the complete primary action area.

Use a natural eye-level camera.
Use approximately a 28–35mm lens feel.
Keep the horizon level.
Avoid extreme wide-angle distortion.
Do not hide major spatial anchors behind foreground objects.

WALKING SPACE:

Keep clear believable pathways between major furniture and entrances.

The environment must support actor blocking such as:
- sitting
- standing
- entering
- exiting
- crossing the room
- two-person dialogue
- approaching another character

VISUAL REQUIREMENTS:

No people.
No pets.
No active story action.
No duplicated furniture.
No surreal architecture.
No impossible geometry.
No temporary handheld story props unless specifically requested.

LIGHTING:

Use soft stable neutral lighting.
Preserve clear visibility in both bright and shadowed areas.
Lighting direction must be easy to read and remain logically consistent.

MATERIALS:

Use realistic materials and believable production design.

Maintain consistent:
- wall finish
- flooring
- furniture materials
- window design
- door design
- fixed decor

STYLE:

Photorealistic cinematic environment.
Grounded.
Believable.
Production-design quality.

TECHNICAL INTENT:

This image must function as a reusable scene map
for future AI-generated shots.

It must allow later prompts such as:
- character seated in Zone A
- character standing near Zone B
- character entering from Zone C
- character crossing from Zone A to Zone F
- over-the-shoulder dialogue
- wide two-shot
- close-up while preserving environment continuity

NEGATIVE GUIDANCE:

No people.
No pets.
No extreme perspective.
No fisheye.
No Dutch angle.
No heavy foreground obstruction.
No shallow depth of field that hides the room.
No duplicated furniture.
No floating objects.
No impossible doors or windows.
No overdecorated clutter.
No text.
No watermark.
```

---

# 12. INPUT FORMAT GỢI Ý

Người dùng có thể nhập:

```text
LOẠI BỐI CẢNH:
phòng khách căn hộ trung lưu

THỜI GIAN:
ban ngày

STYLE:
realistic contemporary microdrama

ANCHOR BẮT BUỘC:
sofa
coffee table
bookshelf
entrance
large window

MOOD:
neutral, slightly warm

MỤC ĐÍCH:
dialogue 2 người, có ngồi và đứng lên
```

AI phải tự tạo prompt hoàn chỉnh.

---

# 13. ENVIRONMENT ZONE OUTPUT

Sau prompt, AI phải tạo một zone map dạng text.

Ví dụ:

```text
ENVIRONMENT ZONES:

ZONE A = main sofa on left side
ZONE B = coffee table in center
ZONE C = bookshelf along rear wall
ZONE D = entrance at back-right
ZONE E = large window on right
ZONE F = open floor between sofa and entrance
```

Zone names phải:
- rõ
- ngắn
- ổn định
- dùng lại được trong Continuity System

---

# 14. KHI NÀO NÊN TẠO NHIỀU ENVIRONMENT VIEW

Một single master view thường đủ cho:
- room nhỏ
- dialogue scene
- office nhỏ
- bedroom
- kitchen
- café nhỏ

Nên tạo thêm supplementary environment views nếu:
- location rất lớn
- có nhiều room nối nhau
- có corridor
- nhiều cửa
- nhiều tầng
- blocking phức tạp
- camera sẽ quay ngược hoàn toàn 180°

Supplementary views nên là:

```text
VIEW A = primary wide master
VIEW B = reverse wide
VIEW C = side wide
```

Nhưng chỉ tạo nếu thật sự cần.

---

# 15. KHÔNG NÊN TẠO ENVIRONMENT SHEET QUÁ PHỨC TẠP

Không cần:
- 10 góc máy
- quá nhiều crop
- quá nhiều decorative angle
- close-up furniture

Mục tiêu là map logic, không phải catalog.

---

# 16. CAMERA CONTINUITY SUPPORT

Environment Master phải giúp xác định:

```text
LEFT
RIGHT
FRONT
BACK
ENTRANCE SIDE
WINDOW SIDE
PRIMARY AXIS OF ACTION
```

Nếu scene có dialogue 2 người, có thể thêm:

```text
Suggested dialogue axis:
between Zone A and Zone B
```

Điều này giúp giữ 180-degree rule.

---

# 17. LIGHTING CONTINUITY SUPPORT

Environment Master nên ghi:

```text
KEY LIGHT DIRECTION:
from right-side window toward left

SECONDARY AMBIENT:
soft interior fill
```

Không cần số lux.

Mục tiêu là tránh shot sau tự đảo ánh sáng.

---

# 18. QUALITY CHECKLIST

Sau khi generate, AI phải kiểm tra:

```text
[ ] Major architecture is readable
[ ] Doors are clear
[ ] Windows are clear
[ ] Furniture layout is clear
[ ] Walking paths are clear
[ ] No duplicated furniture
[ ] No impossible geometry
[ ] No people
[ ] No temporary story props
[ ] No extreme lens distortion
[ ] Horizon is level
[ ] Major anchors are visible
[ ] Lighting direction is readable
[ ] Room can support multiple camera angles
[ ] Room can support character blocking
[ ] Zone map can be defined clearly
```

Nếu không thể chia zone rõ ràng:

> Asset chưa đạt chuẩn production.

---

# 19. KHI NÀO CẦN TẠO ENVIRONMENT ASSET MỚI

Tạo asset mới nếu:
- sang location mới
- room thay đổi kiến trúc
- furniture layout thay đổi lớn
- scene destruction thay đổi permanent
- time period thay đổi production design hoàn toàn
- before/after state là hai môi trường khác nhau rõ rệt

Không tạo asset mới chỉ vì:
- đổi camera angle
- character đi sang phía khác trong cùng room
- emotion đổi
- temporary prop xuất hiện
- lighting shift nhẹ nếu vẫn cùng scene logic

---

# 20. OUTPUT MẶC ĐỊNH

Khi skill được gọi, AI trả về:

## A. ENVIRONMENT SPEC
Tóm tắt world lock.

## B. ENVIRONMENT MASTER PROMPT
Prompt hoàn chỉnh copy-paste được.

## C. ENVIRONMENT ZONES
Zone map dùng cho Seedance Continuity System.

## D. LIGHTING / AXIS NOTES
Nếu cần.

## E. QUALITY CHECKLIST
Checklist ngắn để kiểm tra ảnh.

---

# 21. MỆNH LỆNH CỐT LÕI CHO AI

> Environment Asset là world master, không phải cinematic hero shot.

> Ưu tiên spatial readability hơn visual drama.

> Không đưa character vào Environment Master.

> Không khóa temporary story props vào environment nếu chúng sẽ được di chuyển.

> Phải nhìn rõ architecture, furniture và walking paths.

> Mỗi Environment Master phải có thể chia thành các ZONE dễ hiểu.

> Asset phải đủ rõ để hỗ trợ blocking, screen direction và continuity qua nhiều shot và nhiều cluster.
