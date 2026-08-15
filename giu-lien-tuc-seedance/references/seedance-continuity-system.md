# Seedance Continuity System

## 1. MỤC ĐÍCH

Skill này dùng để tạo prompt Seedance cho AI film / microdrama có nhiều shot và nhiều cụm video 15 giây nối tiếp nhau.

Mục tiêu chính:

- Giữ đồng nhất nhân vật
- Giữ đồng nhất bối cảnh
- Giữ đồng nhất đạo cụ
- Giữ blocking logic
- Giữ pose, facing, gaze và screen direction
- Giữ emotion continuity
- Giữ action continuity
- Giữ prop continuity
- Giữ logic giữa các shot trong cùng một cụm 15s
- Giữ logic giữa nhiều cụm 15s nối tiếp nhau
- Tối ưu chi phí bằng cách ưu tiên image reference thay vì previous video reference
- Hạn chế tối đa lỗi teleport, reset emotion, đổi vị trí, đổi tay cầm đạo cụ, restart action hoặc mất continuity sau camera cut

Skill này hoạt động theo hai cấp:

```text
LEVEL 1 = SHOT CONTINUITY
LEVEL 2 = CLUSTER CONTINUITY
```

---

# 2. INPUT ASSET

## 2.1. CHARACTER MASTER

Ví dụ:

```text
@Image1 = Sarah Character Master
@Image2 = John Character Master
```

Character Master chỉ dùng để khóa:

- Face identity
- Age
- Hairstyle
- Hair color
- Body proportions
- Costume
- Shoes
- Fixed accessories

Không dùng emotion trong Character Master làm emotion mặc định của scene.

---

## 2.2. ENVIRONMENT MASTER

Ví dụ:

```text
@Image3 = Living Room Master
```

Environment Master dùng để khóa:

- Architecture
- Furniture layout
- Doors
- Windows
- Materials
- Lighting direction
- Spatial relationships
- General production design

Bối cảnh nên được chia thành ZONE.

Ví dụ:

```text
ZONE A = sofa
ZONE B = coffee table
ZONE C = bookshelf
ZONE D = entrance
ZONE E = window
ZONE F = open floor
```

Không cần tọa độ pixel.

Mục tiêu là perceptual continuity.

---

## 2.3. PROP MASTER

Ví dụ:

```text
@Image4 = Phone Master
@Image5 = Red Handbag Master
```

Prop Master khóa:

- Shape
- Size
- Color
- Material
- Recognizable details

Prop state phải được quản lý riêng bằng text:

```text
PHONE:
Holder = Sarah
Hand = left
State = screen on
Location = Zone A
```

---

# 3. HỆ THỐNG CONTINUITY HAI CẤP

# LEVEL 1 — SHOT CONTINUITY

Dùng cho nhiều shot trong cùng một generation 15 giây.

Cấu trúc:

```text
INITIAL STATE
    ↓
SHOT 1
    ↓
END STATE 1
    ↓
SHOT 2 START = END STATE 1
    ↓
END STATE 2
    ↓
SHOT 3 START = END STATE 2
    ↓
...
    ↓
FINAL STATE
```

Nguyên tắc:

> Camera cut chỉ thay đổi viewpoint.

Camera cut không được reset:

- Position
- Pose
- Facing
- Gaze
- Emotion
- Physical energy
- Prop state
- Action state

---

# LEVEL 2 — CLUSTER CONTINUITY

Dùng khi một phân đoạn dài được chia thành nhiều cụm 15 giây.

Cấu trúc:

```text
CLUSTER 01
    ↓
FINAL HANDOFF STATE
    +
HANDOFF FRAME
    ↓
CLUSTER 02 INITIAL STATE
    ↓
FINAL HANDOFF STATE
    +
HANDOFF FRAME
    ↓
CLUSTER 03
```

Mỗi cụm không được coi là một scene độc lập.

Cluster sau phải kế thừa chính xác trạng thái narrative của cluster trước.

---

# 4. HANDOFF SYSTEM GIỮA CÁC CLUSTER

Mỗi cluster phải kết thúc bằng một:

```text
FINAL HANDOFF STATE
```

Bao gồm tối thiểu:

```text
POSITION
POSE
FACING
GAZE
EMOTION
PHYSICAL ENERGY
ACTION STATE
PROP STATE
SCREEN DIRECTION
LAST STORY BEAT
```

Ví dụ:

```text
CLUSTER 01 FINAL HANDOFF

SARAH:
ZONE: A
POSE: standing beside sofa
FACING: John
GAZE: John
HANDS: phone in left hand
EMOTION:
fear 3
anger 7
confidence 6
ENERGY: tense but controlled

JOHN:
ZONE: B
POSE: standing near coffee table
FACING: Sarah
GAZE: Sarah

ACTION STATE:
Sarah has just finished standing.
She has NOT stepped toward John yet.
She has NOT started the next sentence yet.

PROP:
Phone remains in Sarah's LEFT hand.
Screen is on.

SCREEN DIRECTION:
Sarah = frame-left
John = frame-right

LAST STORY BEAT:
Sarah has finally gathered enough courage to confront John.
```

Cluster tiếp theo phải bắt đầu từ state này.

---

# 5. HANDOFF FRAME

Nếu muốn tăng continuity mà không tốn thêm generation:

Dùng LAST FRAME của cluster trước làm image reference cho cluster sau.

Ví dụ:

```text
@Image1 = Sarah Master
@Image2 = John Master
@Image3 = Living Room Master
@Image4 = Previous Cluster Last Frame
```

Vai trò:

```text
Use @Image4 ONLY as the immediate continuity handoff reference
for the opening state of this sequence.

Preserve from @Image4:

- approximate character positions
- pose
- body orientation
- eyelines
- relative distance
- prop possession
- prop hand
- screen direction
- immediate action state

Do not use @Image4 to redesign character identity.
Do not use @Image4 to redesign the environment.
```

Character identity vẫn lấy từ Character Master.

Environment identity vẫn lấy từ Environment Master.

Handoff Frame chỉ truyền trạng thái tức thời.

---

# 6. HANDOFF POSE

Không nên kết thúc cluster ở giữa một motion phức tạp nếu không cần thiết.

Ưu tiên kết thúc ở một stable handoff pose:

```text
standing still
sitting still
holding eye contact
holding a prop steadily
having just completed an action
```

Tránh nếu có thể:

```text
halfway standing
mid-step
mid-turn
mid-hug
mid-fight
mid-object-transfer
```

Khuyến nghị:

Giữ final pose khoảng 0.3–0.5 giây trước khi hết cluster nếu nhịp cảnh cho phép.

---

# 7. MASTER PROMPT STRUCTURE — CLUSTER 01

```text
@Image1 = [Character A Master]
@Image2 = [Character B Master]
@Image3 = [Environment Master]
@Image4 = [Prop Master, if any]

REFERENCE LOCK:

Use @Image1 only as the exact identity reference for Character A.

Use @Image2 only as the exact identity reference for Character B.

Use @Image3 as the fixed environment reference.

Use @Image4 as the exact visual identity reference for the prop.

Preserve character identity, costume, environment architecture,
furniture layout and prop appearance throughout the sequence.


GLOBAL SCENE CONTINUITY:

This is ONE continuous narrative scene composed of multiple cinematic shots.

Every shot continues from the exact physical, spatial and emotional state
established by the previous shot.

Camera cuts change viewpoint only.

Camera cuts must NOT reset:
position,
pose,
facing direction,
eyeline,
emotion,
physical energy,
prop state,
or action state.


ENVIRONMENT ZONES:

ZONE A = [...]
ZONE B = [...]
ZONE C = [...]
ZONE D = [...]
ZONE E = [...]


INITIAL STATE:

CHARACTER A:
ZONE:
POSE:
FACING:
GAZE:
HANDS:
EMOTION:
ENERGY:
PROP STATE:

CHARACTER B:
ZONE:
POSE:
FACING:
GAZE:
HANDS:
EMOTION:
ENERGY:
PROP STATE:


SHOT 1 — [TIME]:

CAMERA:
[...]

ACTION:
[one main action beat]

EMOTIONAL CHANGE:
[...]

END STATE:
[exact state needed by Shot 2]


SHOT 2 — [TIME]:

CUT TO:
[...]

Continue from the exact END STATE of Shot 1.

ACTION:
[...]

END STATE:
[...]


SHOT 3 — [TIME]:

CUT TO:
[...]

Continue from Shot 2.

ACTION:
[...]

END STATE:
[...]


SHOT 4 — [TIME]:

CUT TO:
[...]

Continue from Shot 3.

ACTION:
[...]

END STATE:
[...]


SHOT 5 — [TIME]:

CUT TO:
[...]

Continue from Shot 4.

ACTION:
[...]

END STATE:
[...]


SHOT 6 — [ONLY IF REQUIRED]:

CUT TO:
[...]

Continue from Shot 5.

ACTION:
[...]

END STATE:
[...]


FINAL HANDOFF STATE:

CHARACTER A:
ZONE:
POSE:
FACING:
GAZE:
HANDS:
EMOTION:
ENERGY:
PROP STATE:

CHARACTER B:
ZONE:
POSE:
FACING:
GAZE:
HANDS:
EMOTION:
ENERGY:
PROP STATE:

ACTION STATE:
[...]

SCREEN DIRECTION:
[...]

LAST STORY BEAT:
[...]

This exact state will become the opening continuity state of the next cluster.


GLOBAL CONTINUITY LOCK:

No teleporting.
No unexplained repositioning.
No pose reset after cuts.
No emotional reset after cuts.
No sudden emotional transformation.
No costume change.
No hairstyle change.
No identity drift.
No furniture relocation.
No prop disappearance.
No prop changing hands without visible action.
No action restart after a cut.
No unexplained eyeline change.
No swapping screen positions unless shown.
```

---

# 8. MASTER PROMPT STRUCTURE — CLUSTER 02+

Cluster 02 trở đi phải có PREVIOUS CLUSTER HANDOFF.

```text
@Image1 = [Character A Master]
@Image2 = [Character B Master]
@Image3 = [Environment Master]
@Image4 = [Previous Cluster Last Frame]
@Image5 = [Prop Master, if required]


REFERENCE ROLES:

Use @Image1 and @Image2 only for exact character identity.

Use @Image3 for the fixed environment identity and layout.

Use @Image4 ONLY as the immediate continuity handoff reference
from the previous cluster.

Use @Image5 for the exact prop identity if required.


PREVIOUS CLUSTER HANDOFF:

This sequence begins immediately after the previous sequence.

No narrative time has passed.

No character has moved off-screen between sequences.

No prop has changed position or hands between sequences.

No emotion has reset between sequences.

No action has advanced before this sequence begins.


INITIAL STATE:

Copy the exact FINAL HANDOFF STATE from the previous cluster.

CHARACTER A:
ZONE:
POSE:
FACING:
GAZE:
HANDS:
EMOTION:
ENERGY:
PROP STATE:

CHARACTER B:
ZONE:
POSE:
FACING:
GAZE:
HANDS:
EMOTION:
ENERGY:
PROP STATE:

ACTION STATE:
[...]

SCREEN DIRECTION:
[...]

EMOTIONAL RESIDUE:
[describe the emotional state carried over from the previous cluster]

IMPORTANT:

Do not advance the story before Shot 1 begins.


SHOT 1 — [TIME]:

CAMERA:
[...]

Continue from the exact opening state.

ACTION:
[...]

EMOTIONAL CHANGE:
[...]

END STATE:
[...]


SHOT 2:
[...]

SHOT 3:
[...]

SHOT 4:
[...]

SHOT 5:
[...]

SHOT 6:
[only if required]


FINAL HANDOFF STATE:

[complete state for the next cluster]


GLOBAL CONTINUITY LOCK:

The beginning of this sequence must feel like a direct continuation
of the previous 15-second sequence.

Do not reinterpret the character's starting pose.

Do not relocate characters before Shot 1.

Do not reset emotion.

Do not reset prop state.

Do not swap screen direction.

Do not restart an action already completed.

Camera cut changes viewpoint only.
Narrative state remains continuous.
```

---

# 9. EMOTION CONTINUITY

Emotion không được đổi chỉ vì sang shot mới hoặc cluster mới.

Sai:

```text
Cluster 1 end:
Fear 9

Cluster 2 start:
Confident 9
```

Đúng:

```text
Fear 9
→ disbelief
→ controlled breathing
→ restrained anger
→ determination
```

Có thể quản lý bằng numerical state:

```text
Fear: 9 → 7 → 5 → 3
Anger: 1 → 3 → 6 → 8
Confidence: 1 → 2 → 5 → 7
```

Cluster mới phải bắt đầu với:

```text
EMOTIONAL RESIDUE:

The character begins with the exact emotional residue
from the previous cluster.

Do not reset the performance.

Traces of the previous emotion remain visible.
```

---

# 10. ACTION CONTINUITY

Mọi action phải có trạng thái.

Ví dụ:

Cluster 1 kết thúc:

```text
ACTION STATE:

Sarah's right hand is already on the door handle.

The door is approximately 20% open.

She has not stepped through yet.
```

Cluster 2:

```text
START ACTION STATE:

Sarah's right hand remains on the handle.

The door remains approximately 20% open.

She continues pulling the door open.

Only then does she step through.
```

Không được:

- đóng cửa lại
- mở lại từ đầu
- đổi tay
- teleport qua cửa

---

# 11. PROP CONTINUITY

Mọi prop quan trọng phải có state.

Ví dụ:

```text
PHONE:

Holder = Sarah
Hand = left
State = screen on
Orientation = screen toward Sarah
```

Nếu Sarah đặt phone xuống bàn:

```text
ACTION:

Sarah visibly places the phone on the near-left edge of coffee table B.

END PROP STATE:

Phone:
Location = coffee table B
Holder = none
State = screen on
```

Cluster sau phải kế thừa đúng state.

---

# 12. SCREEN DIRECTION / 180-DEGREE RULE

Đặc biệt quan trọng với dialogue.

Ví dụ:

```text
SCREEN DIRECTION:

Sarah established screen-left.
John established screen-right.

Maintain the established axis of action.

Do not cross the 180-degree line
unless explicitly instructed.
```

Cluster sau không được tự động đảo:

```text
Sarah right
John left
```

nếu chưa có shot hoặc camera movement hợp lý để thiết lập lại axis.

---

# 13. BLOCKING CONTINUITY

Dùng ZONE thay vì pixel coordinate.

Ví dụ:

```text
SHOT 1:
Sarah = Zone A
John = Zone B

SHOT 2:
Sarah = Zone A
John = Zone B

SHOT 3:
Sarah = Zone A
Pose = sitting → standing

SHOT 4:
Sarah = Zone A → Zone F
John = Zone B
```

Nếu movement không được mô tả:

> Nhân vật phải giữ nguyên zone.

---

# 14. LOGIC CẢM XÚC + HÀNH ĐỘNG

Khi người dùng đưa scene thô, AI phải tự phân tích theo:

```text
STIMULUS
→ PROCESSING
→ REACTION
→ EMOTIONAL SHIFT
→ PHYSICAL ACTION
→ PAYOFF
```

Ví dụ:

```text
John buộc tội Sarah
↓
Sarah hấp thụ thông tin
↓
Sarah freeze
↓
Fear chuyển thành restrained anger
↓
Sarah đứng lên
↓
Sarah phản biện
```

Không được bỏ PROCESSING hoặc REACTION nếu điều đó làm emotion nhảy quá nhanh.

---

# 15. SHOT COUNT TRONG 15 GIÂY

## 4 SHOT

Dùng khi:

- Emotion mạnh
- Dialogue chậm
- Physical action phức tạp
- Cần reaction beat dài

Ví dụ:

```text
0.0–3.5
3.5–7.0
7.0–11.0
11.0–15.0
```

---

## 5 SHOT — DEFAULT

Khuyến nghị cho microdrama.

Ví dụ:

```text
0.0–3.0
3.0–5.5
5.5–8.0
8.0–11.5
11.5–15.0
```

Không bắt buộc chia đều.

---

## 6 SHOT

Chỉ dùng khi action ngắn hoặc pacing nhanh.

Nếu có emotional transformation lớn:

> Ưu tiên 4–5 shot.

---

# 16. ONE ACTION BEAT PER SHOT

Không nhồi:

```text
cry
realize truth
become angry
stand
walk
slap
```

trong cùng shot ngắn.

Nên chia:

```text
SHOT 1 = Stimulus
SHOT 2 = Reaction
SHOT 3 = Emotional turning point
SHOT 4 = Physical transition
SHOT 5 = Payoff
```

---

# 17. STATE FORMAT NGẮN CHO PRODUCTION

Dùng:

```text
CHARACTER:
ZONE:
POSE:
FACING:
GAZE:
EMOTION:
ENERGY:
HANDS:
PROP:
ACTION STATE:
```

Ví dụ:

```text
SARAH:
ZONE: A
POSE: standing beside sofa
FACING: John
GAZE: John
EMOTION: fear 3 / anger 7 / confidence 6
ENERGY: tense but controlled
HANDS: phone in left hand
PROP: phone screen on
ACTION STATE: has just finished standing
```

---

# 18. OUTPUT FORMAT KHI SKILL ĐƯỢC GỌI

AI phải trả về:

## A. ASSET MAPPING

```text
@Image1 = ...
@Image2 = ...
@Image3 = ...
@Image4 = ...
```

## B. ENVIRONMENT ZONES

```text
ZONE A = ...
ZONE B = ...
...
```

## C. CLUSTER STATUS

Nếu là Cluster 01:

```text
SCENE INITIAL STATE
```

Nếu là Cluster 02+:

```text
PREVIOUS CLUSTER HANDOFF
```

## D. SEEDANCE PROMPT

Prompt hoàn chỉnh, copy-paste được.

## E. FINAL HANDOFF STATE

State cuối để dùng cho cluster kế tiếp.

---

# 19. INPUT FORMAT GỢI Ý

Người dùng có thể nhập:

```text
NHÂN VẬT:
@Image1 Sarah
@Image2 John

ĐỊA ĐIỂM:
@Image3 Living Room

ĐẠO CỤ:
@Image4 Phone

CLUSTER:
02

PREVIOUS CLUSTER FINAL STATE:
Sarah đứng cạnh sofa, phone tay trái,
fear 3, anger 7.
John đứng cạnh coffee table.

HANDOFF FRAME:
@Image5

THỜI LƯỢNG:
15s

SỐ SHOT:
5

NỘI DUNG:
Sarah bắt đầu phản bác John.
John bất ngờ.
Sarah bước một bước tới.
John im lặng.
Sarah nói câu cuối.

CAMERA:
Tự đề xuất.
```

AI phải tự tạo prompt đúng cấu trúc continuity.

---

# 20. CÔNG THỨC NHỚ NHANH

## Trong một cluster:

```text
ASSET
→ INITIAL STATE
→ SHOT
→ STATE
→ SHOT
→ STATE
→ FINAL STATE
```

## Giữa nhiều cluster:

```text
CLUSTER 01
→ HANDOFF STATE
+ HANDOFF FRAME
→ CLUSTER 02
→ HANDOFF STATE
+ HANDOFF FRAME
→ CLUSTER 03
```

## Cốt lõi:

```text
CHARACTER MASTER = WHO

ENVIRONMENT MASTER = WHERE

PROP MASTER = WHAT

TEXT STATE = EXACT CURRENT STATE

HANDOFF FRAME = IMMEDIATE VISUAL CONTINUITY

SHOT PROMPT = WHAT HAPPENS NEXT
```

---

# 21. MỆNH LỆNH CỐT LÕI CHO AI

Khi sử dụng skill này:

> Không coi từng shot là một scene độc lập.

> Không coi từng cluster 15 giây là một scene độc lập.

> Toàn bộ phân đoạn phải được hiểu là một chuỗi state liên tục.

> Shot sau kế thừa state của shot trước.

> Cluster sau kế thừa FINAL HANDOFF STATE của cluster trước.

> Nếu có Handoff Frame, dùng nó để giữ trạng thái hình ảnh tức thời.

> Character Master khóa identity.

> Environment Master khóa world.

> Prop Master khóa object identity.

> Text State khóa blocking, pose, emotion, gaze, prop state và action state.

> Camera cut chỉ thay đổi viewpoint.

> Mọi thay đổi quan trọng về position, pose, emotion, prop hoặc action phải có nguyên nhân và phải xảy ra hợp lý trên màn hình.
