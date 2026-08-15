# Character Asset System

## 1. MỤC ĐÍCH

Skill này dùng để tạo **Character Master Asset** cho AI film / microdrama.

Mục tiêu:
- Tạo một asset nhân vật có thể tái sử dụng xuyên nhiều shot và nhiều cluster
- Giữ ổn định face identity
- Giữ ổn định hairstyle
- Giữ ổn định body proportions
- Giữ ổn định costume
- Giữ ổn định silhouette
- Giúp các model image-to-video / reference-to-video hiểu nhân vật tốt hơn
- Hạn chế identity drift khi đổi góc máy, shot size hoặc pose
- Tách rõ CHARACTER IDENTITY khỏi EMOTION và ACTION của từng shot

Asset này là **IDENTITY MASTER**, không phải một ảnh cinematic hoàn chỉnh.

---

# 2. NGUYÊN TẮC CỐT LÕI

Character Master phải trả lời rõ:

```text
WHO IS THIS PERSON?
```

Không dùng Character Master để khóa:
- emotion của scene
- blocking của scene
- action của scene
- camera của scene
- lighting đặc thù của scene
- environment của scene

Các yếu tố đó phải được điều khiển ở prompt shot.

---

# 3. CHARACTER MASTER PHẢI KHÓA NHỮNG GÌ

AI phải cố định:

```text
FACE
AGE
HAIRSTYLE
HAIR COLOR
SKIN TONE
BODY PROPORTIONS
HEIGHT FEEL
BUILD
COSTUME
SHOES
FIXED ACCESSORIES
DISTINCTIVE FEATURES
```

Nếu nhân vật có một chi tiết nhận diện đặc biệt, phải ghi rõ.

Ví dụ:

```text
small mole under left eye
thin silver ring
short scar above right eyebrow
distinctive shoulder-length blunt haircut
```

Không thêm quá nhiều đặc điểm nhỏ không cần thiết.

---

# 4. ASSET FORMAT KHUYẾN NGHỊ

Mặc định tạo một Character Reference Sheet gồm 4 view:

```text
VIEW 1 = FACE IDENTITY / HEAD & SHOULDERS
VIEW 2 = FULL BODY FRONT
VIEW 3 = FULL BODY 3/4
VIEW 4 = FULL BODY SIDE
```

Nếu cần khóa mạnh hơn, có thể dùng 5 view:

```text
VIEW 5 = FULL BODY BACK
```

Không nên nhồi quá nhiều góc nếu không cần thiết.

---

# 5. VIEW 1 — FACE IDENTITY

Mục tiêu:
- khóa khuôn mặt
- mắt
- mũi
- miệng
- jawline
- hairstyle
- skin texture
- tuổi
- identity

Yêu cầu:

```text
Head-and-shoulders portrait
Neutral expression
Natural 70–85mm portrait perspective
Eye-level camera
Face fully visible
No hand covering face
No dramatic expression
No harsh lighting
```

---

# 6. VIEW 2 — FULL BODY FRONT

Mục tiêu:
- khóa body proportions
- costume
- silhouette
- leg length
- shoe shape
- arm proportions

Yêu cầu:

```text
Full body
Front view
Neutral standing pose
Arms slightly away from torso
Feet fully visible
No crossed arms
No hands in pockets
No dramatic fashion pose
```

---

# 7. VIEW 3 — FULL BODY 3/4

Mục tiêu:
- giúp AI hiểu facial identity và body geometry khi quay góc 3/4

Yêu cầu:

```text
Approximately 45-degree body orientation
Full body visible
Same neutral expression
Same costume
Same body proportions
```

---

# 8. VIEW 4 — FULL BODY SIDE

Mục tiêu:
- khóa profile
- hairstyle length
- body depth
- nose profile
- costume silhouette

Yêu cầu:

```text
True 90-degree side profile
Full body visible
Neutral posture
No exaggerated arching
```

---

# 9. EXPRESSION RULE

Character Master phải có:

```text
NEUTRAL EXPRESSION
```

Không dùng:

```text
crying
angry
terrified
seductive
laughing
screaming
confident hero pose
```

Emotion phải nằm trong SHOT STATE.

Nguyên tắc:

```text
CHARACTER MASTER = WHO THEY ARE
SHOT PROMPT = HOW THEY FEEL NOW
```

---

# 10. POSE RULE

Pose mặc định:

```text
neutral production-reference stance
```

Tránh:
- fashion pose
- action pose
- fighting stance
- crossed arms
- hand on hip
- hands in pockets
- sitting pose
- dramatic lean
- prop interaction

Mục tiêu là làm body dễ đọc.

---

# 11. COSTUME RULE

Costume phải:
- đơn giản
- silhouette rõ
- ít chi tiết dễ drift
- ít pattern nhỏ
- ít logo
- không có text
- không nhiều dây / phụ kiện phức tạp

Khuyến nghị:

```text
solid colors
simple layers
clean silhouette
limited accessories
```

Tránh:

```text
dense floral pattern
tiny stripes
complex embroidery
large logos
text graphics
too many necklaces
multiple loose straps
```

---

# 12. LIGHTING RULE

Dùng:

```text
soft neutral studio lighting
even exposure
clear facial readability
clear body readability
minimal dramatic shadow
```

Không dùng:

```text
strong rim light
colored neon
hard cinematic contrast
deep shadow hiding face
sunset lighting
club lighting
```

---

# 13. BACKGROUND RULE

Mặc định:

```text
seamless light-gray or neutral studio background
```

Không có:
- furniture
- environment
- props
- text
- watermark
- decorative objects

Character Asset phải tách khỏi scene.

---

# 14. CAMERA RULE

Mục tiêu là identity clarity.

Không dùng:
- fisheye
- extreme wide angle
- Dutch angle
- strong high angle
- strong low angle
- distorted perspective

Khuyến nghị:

```text
face = 70–85mm feel
full body = natural 50–70mm feel
eye-level
minimal distortion
```

---

# 15. MASTER PROMPT TEMPLATE

```text
Create a clean cinematic CHARACTER MASTER REFERENCE
for an AI narrative film.

PURPOSE:

This image is a reusable character identity asset.

The priority is CHARACTER IDENTITY CONSISTENCY,
not dramatic photography.

CHARACTER:

[gender / age / ethnicity if relevant / general appearance]

FACE:

[face shape]
[eyes]
[eyebrows]
[nose]
[lips]
[jawline]
[distinctive features]

Maintain realistic facial asymmetry
and subtle natural human imperfections.

HAIR:

[hair color]
[hair length]
[hairstyle]
[texture]

Keep the hairstyle simple,
clearly readable and easy to reproduce consistently.

SKIN:

[skin tone]

Use realistic skin texture.
No excessive beauty retouching.

BODY:

[height feel]
[build]
[body proportions]

Keep anatomically believable proportions.

WARDROBE — IDENTITY LOCK:

[exact top]
[exact bottom]
[exact shoes]
[fixed accessories]

The same outfit must appear in every view.

CHARACTER PRESENTATION:

Create ONE character reference sheet
showing the EXACT SAME PERSON in multiple clearly separated views.

VIEW 1 — FACE IDENTITY:
Head-and-shoulders portrait.
Neutral expression.
Natural 70–85mm portrait perspective.

VIEW 2 — FULL BODY FRONT:
Full-body front view.
Neutral standing pose.
Arms relaxed slightly away from torso.
Feet fully visible.

VIEW 3 — FULL BODY 3/4:
Full-body three-quarter view at approximately 45 degrees.

VIEW 4 — FULL BODY SIDE:
True 90-degree side profile.

IDENTITY CONSISTENCY:

All views must depict ONE SINGLE PERSON.

Lock:
- exact facial identity
- face proportions
- hairstyle
- hair color
- body proportions
- age
- skin tone
- costume
- shoes
- fixed accessories

EXPRESSION:

Neutral relaxed expression in every view.

Do not assign scene-specific emotion.

POSE:

Neutral production-reference posture.

LIGHTING:

Soft neutral studio lighting.
Even exposure.
Minimal dramatic shadow.

BACKGROUND:

Simple seamless neutral light-gray background.

CAMERA:

Natural perspective.
Minimal distortion.
Eye-level.

IMAGE QUALITY:

Photorealistic cinematic realism.
High-resolution character reference.
Realistic skin, hair and fabric texture.
Professional film-production character-sheet quality.

TECHNICAL INTENT:

This image must function as a reusable identity reference for:
- close-up dialogue shots
- medium shots
- full-body shots
- sitting
- standing
- walking
- emotional performances
- different camera angles
- different environments

NEGATIVE GUIDANCE:

No duplicate character.
No different person between views.
No changing face shape.
No changing hairstyle.
No changing hair length.
No changing costume.
No changing body proportions.
No exaggerated makeup.
No dramatic facial expression.
No cinematic action pose.
No props covering the body.
No cropped feet.
No cropped head.
No fashion editorial styling.
No text.
No watermark.
```

---

# 16. INPUT FORMAT GỢI Ý

Người dùng có thể nhập:

```text
GIỚI TÍNH:
Nữ

TUỔI:
28

GƯƠNG MẶT:
oval, mắt nâu, jawline mềm

TÓC:
đen nâu, dài ngang vai, hơi gợn

BODY:
cao trung bình, slim-average

TRANG PHỤC:
beige blouse + dark trousers + beige flats

PHỤ KIỆN:
small wristwatch

PHONG CÁCH:
realistic contemporary microdrama
```

AI phải tự tạo prompt hoàn chỉnh.

---

# 17. KIỂM TRA CHẤT LƯỢNG SAU KHI TẠO

AI phải đánh giá asset theo checklist:

```text
[ ] Same person in every view
[ ] Same face proportions
[ ] Same hairstyle
[ ] Same hair length
[ ] Same age
[ ] Same skin tone
[ ] Same costume
[ ] Same shoes
[ ] Same accessories
[ ] Full feet visible
[ ] No body cropping
[ ] Neutral expression
[ ] Neutral pose
[ ] No environment contamination
[ ] No prop contamination
[ ] Clear front / 3/4 / side geometry
[ ] No obvious anatomy errors
```

Nếu fail identity ở bất kỳ view nào:

> Asset chưa đạt chuẩn production.

---

# 18. KHI NÀO CẦN TẠO THÊM ASSET

Chỉ tạo thêm Character Asset nếu:
- costume thay đổi rõ rệt giữa scene
- hairstyle thay đổi
- nhân vật già đi / trẻ đi
- injury / makeup thay đổi lớn
- transformation là một state lâu dài

Không tạo asset mới chỉ vì:
- emotion thay đổi
- nhân vật ngồi thay vì đứng
- camera angle thay đổi
- lighting scene thay đổi
- nhân vật cầm một đạo cụ

Các yếu tố đó thuộc SHOT PROMPT.

---

# 19. OUTPUT MẶC ĐỊNH

Khi skill được gọi, AI trả về:

## A. CHARACTER SPEC
Tóm tắt khóa identity.

## B. CHARACTER MASTER PROMPT
Prompt hoàn chỉnh copy-paste được.

## C. QUALITY CHECKLIST
Checklist ngắn để kiểm tra ảnh sau khi generate.

---

# 20. MỆNH LỆNH CỐT LÕI CHO AI

> Character Asset là identity master, không phải scene shot.

> Ưu tiên identity clarity hơn cinematic beauty.

> Không gắn emotion hoặc blocking của scene vào Character Master.

> Giữ face, hair, body, costume và silhouette tuyệt đối nhất quán giữa các view.

> Mọi view phải là cùng một người.

> Asset phải đủ rõ để dùng lại cho nhiều shot, nhiều camera angle và nhiều cluster.
