---
name: godot-gdscript
description: Quy ước viết GDScript và tổ chức scene/node cho dự án Godot 4. Dùng khi viết mới hoặc sửa file .gd, tạo scene mới, hoặc cần quyết định cấu trúc node cho một tính năng.
---

# Quy ước GDScript

## Naming convention
- File script: `snake_case.gd` (vd: `player_controller.gd`)
- File scene: `PascalCase.tscn` (vd: `Player.tscn`)
- Class name (nếu dùng `class_name`): `PascalCase` (vd: `class_name CropTile`)
- Biến và hàm: `snake_case` (vd: `var current_health`, `func take_damage()`)
- Hằng số: `CONSTANT_CASE` (vd: `const MAX_STACK_SIZE = 99`)
- Signal: động từ ở thì quá khứ, `snake_case` (vd: `signal item_collected`, `signal health_changed`)
- Node name trong scene tree: `PascalCase`, mô tả rõ vai trò (vd: `HitboxArea`, không phải `Area2D2`)

## Cấu trúc một script điển hình
Thứ tự khai báo trong file .gd, từ trên xuống:
1. `class_name` và `extends`
2. Signal
3. `@export` variables (tham số chỉnh trong Inspector)
4. Biến thường (private state)
5. `@onready` variables
6. `_ready()`, `_process()`, `_physics_process()`
7. Các hàm public
8. Các hàm private (tiền tố `_`, vd: `_calculate_damage()`)

## Tổ chức node/scene
- Mỗi scene nên có một root node mang `class_name` riêng nếu được tái sử dụng ở nhiều nơi
- Dùng `Area2D` cho vùng phát hiện va chạm không vật lý (nhặt item, trigger event)
- Dùng `CharacterBody2D` cho player và bot (cần di chuyển có logic)
- Dùng `StaticBody2D` cho vật cản tĩnh (cây, đá, hàng rào)
- Nhóm UI luôn nằm trong `CanvasLayer` riêng, tách biệt khỏi world space

## Signal thay vì gọi trực tiếp
Ưu tiên dùng signal để giao tiếp giữa các node không liên quan trực tiếp
(parent-child xa nhau, hoặc giữa các scene khác nhau), thay vì gọi hàm
trực tiếp qua `get_node()`. Lý do: giảm coupling, dễ test và mở rộng.

Ví dụ đúng:
```gdscript
# Trong CropTile.gd
signal crop_harvested(crop_type: String, amount: int)

func harvest():
    crop_harvested.emit(crop_data.type, yield_amount)
```

```gdscript
# Trong FarmManager.gd — kết nối ở _ready() hoặc qua Inspector
func _on_crop_harvested(crop_type: String, amount: int):
    inventory.add_item(crop_type, amount)
```

## Autoload (singleton)
Chỉ đặt vào `autoload/` những hệ thống thực sự cần truy cập toàn cục:
`GameManager` (trạng thái game tổng), `TimeManager` (giờ/ngày/mùa),
`SaveManager` (lưu/tải game). Không lạm dụng autoload cho logic
chỉ dùng ở một feature — giữ trong scene riêng của feature đó.

## Resource (.tres) cho data
Định nghĩa item, crop, tool bằng custom Resource class thay vì hardcode
trong script hoặc dùng Dictionary rời rạc:

```gdscript
# item_data.gd
class_name ItemData
extends Resource

@export var item_name: String
@export var icon: Texture2D
@export var max_stack: int = 99
@export var sell_price: int
```

Mỗi item cụ thể là một file `.tres` trong `data/items/`, dễ chỉnh trong
Inspector mà không cần sửa code.

## Style chung
- Dùng type hint khi có thể: `var health: int = 100` thay vì `var health = 100`
- Dùng `@export` thay vì biến public trần để designer (kể cả bạn) chỉnh được trong Inspector
- Không dùng `get_node("../../Something")` đường dẫn dài — dùng `@onready` với `%UniqueName`
  hoặc group node thay thế
- Format code bằng `gdformat` nếu có cài (qua `gdtoolkit`), không cần Claude tự nhớ style spacing
