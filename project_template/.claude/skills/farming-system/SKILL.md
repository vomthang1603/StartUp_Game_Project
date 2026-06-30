---
name: farming-system
description: Logic hệ thống canh tác (xen canh, luân canh, mùa vụ) và bot tự động hỗ trợ nông trại. Dùng khi code liên quan đến trồng cây, độ phì đất, công thức buff giữa các loại cây, hoặc hành vi bot (state machine, pathfinding, task queue).
---

# Hệ thống Farming & Bot Automation

Tài liệu thiết kế đầy đủ (lý do thiết kế, bảng buff chi tiết, ví dụ luồng chơi)
nằm trong `agent_docs/game-design.md`. File này tập trung vào hướng dẫn
triển khai kỹ thuật.

## Cấu trúc data cây trồng
Mỗi loại cây là một Resource `.tres` trong `data/crops/`, dùng class sau:

```gdscript
# crop_data.gd
class_name CropData
extends Resource

@export var crop_name: String
@export var growth_time_days: int
@export var valid_seasons: Array[String]  # vd: ["spring", "fall"]
@export var sell_price: int
@export var companion_crops: Array[String] = []  # tên các crop cho buff khi trồng cạnh
@export var soil_fertility_cost: int = 20  # độ phì đất giảm sau khi thu hoạch
@export var is_soil_restorer: bool = false  # true cho cây họ đậu — phục hồi độ phì
```

## Logic độ phì đất (soil fertility)
Mỗi ô đất (`scenes/farming/SoilTile.tscn`) giữ một biến `fertility: int`
(0–100, mặc định 100). Khi thu hoạch:
- Nếu cây vừa trồng giống loại đã trồng vụ trước trên cùng ô → giảm
  `soil_fertility_cost` của crop đó
- Nếu khác loại (đã luân canh) → giảm một nửa mức phạt
- Nếu cây có `is_soil_restorer = true` → cộng lại fertility thay vì trừ

Dưới ngưỡng 40 fertility, nhân năng suất thu hoạch với hệ số 0.7.

## Logic xen canh (companion planting)
Khi trồng cây mới, kiểm tra 8 ô liền kề (hoặc 4 ô theo trục, tùy balance):
nếu có ô chứa crop nằm trong `companion_crops` của cây đang trồng, áp dụng
buff (tăng tốc độ lớn hoặc tăng năng suất — quyết định cụ thể nằm trong
game-design.md). Tính buff ở thời điểm trồng, lưu vào ô đất, không tính lại
real-time mỗi frame.

## Mùa vụ
`TimeManager` (autoload) phát signal `season_changed(new_season: String)`.
`SoilTile` lắng nghe signal này; nếu cây hiện tại không nằm trong
`valid_seasons` của nó, áp dụng phạt năng suất hoặc đánh dấu cây chết,
tùy mức độ khắc nghiệt muốn balance.

## Bot — kiến trúc chung
Mỗi loại bot (`scenes/bot/WaterBot.tscn`, `SeedBot.tscn`, v.v.) dùng chung
một state machine cơ bản:

```
IDLE → tìm việc cần làm trong zone được gán
  → nếu tìm thấy: MOVING_TO_TARGET (dùng NavigationAgent2D)
  → đến nơi: PERFORMING_ACTION (tưới/gieo/gặt, có animation + thời gian chờ)
  → xong: quay lại IDLE
  → nếu không tìm thấy việc: chờ (IDLE) cho đến khi có signal báo việc mới
```

Triển khai state bằng enum đơn giản, không cần plugin Behavior Tree ngoài
ở giai đoạn MVP:

```gdscript
enum BotState { IDLE, MOVING_TO_TARGET, PERFORMING_ACTION }
var current_state: BotState = BotState.IDLE
```

## Bot — tìm việc (task queue)
Bot không quét toàn map mỗi frame (tốn performance). Thay vào đó:
- Zone được gán cho bot là một `Area2D` hoặc danh sách tọa độ ô đất cụ thể
- Khi một ô đất trong zone đổi trạng thái cần xử lý (đất khô, cây chín),
  ô đất đó tự phát signal (vd: `tile_needs_water`) thay vì bot phải tự kiểm tra
- Bot lắng nghe signal trong zone của mình, thêm vào một `Array` task nội bộ,
  xử lý theo thứ tự ưu tiên đơn giản (FIFO là đủ cho MVP, ưu tiên phức tạp
  hơn để sau)

## Bot — di chuyển
Dùng `NavigationAgent2D` có sẵn trong Godot, không tự code A*:
```gdscript
@onready var nav_agent: NavigationAgent2D = $NavigationAgent2D

func move_to(target_position: Vector2):
    nav_agent.target_position = target_position

func _physics_process(delta):
    if current_state == BotState.MOVING_TO_TARGET:
        var next_point = nav_agent.get_next_path_position()
        velocity = global_position.direction_to(next_point) * speed
        move_and_slide()
        if nav_agent.is_navigation_finished():
            current_state = BotState.PERFORMING_ACTION
```
Cần bake `NavigationRegion2D` cho map trước khi bot hoạt động được.

## Phạm vi MVP — nhắc lại
Bản đầu chỉ làm 1 loại bot (khuyến nghị: tưới nước) để verify toàn bộ
pipeline state machine + navigation + task signal hoạt động ổn định,
trước khi nhân rộng sang Bot Gieo Hạt và Bot Thu Hoạch. Không tự ý thêm
Bot Xây Dựng hoặc priority list phức tạp ở giai đoạn này — xem phần
"Scope MVP" trong `agent_docs/game-design.md`.
