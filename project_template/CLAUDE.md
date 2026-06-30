# [Tên game] — Farming & Foraging Sim

## Mục đích dự án
Game 2D pixel art farming + foraging top-down, lấy cảm hứng từ Stardew Valley.
Người chơi thu thập tài nguyên, canh tác với xen canh/luân canh, và có thể dùng
bot tự động hỗ trợ vận hành trang trại ở giai đoạn giữa/cuối game.

Chi tiết thiết kế gameplay đầy đủ: xem `agent_docs/game-design.md`.
Kế hoạch phát triển theo timeline: xem `agent_docs/roadmap.md`.

## Tech stack
- Engine: Godot 4.3, ngôn ngữ: GDScript
- Version control: Git + Git LFS (asset binary)
- Target platform: Windows, Mac (Early Access qua itch.io rồi Steam)

## Cấu trúc thư mục (tổ chức theo tính năng)
```
scenes/
  player/     - nhân vật, controller, animation
  farming/    - hệ thống canh tác, ô đất, cây trồng
  bot/        - bot tự động (tưới, gieo hạt, thu hoạch)
  shop/       - UI và logic mua bán
  ui/         - HUD, menu, inventory UI
  world/      - tilemap, map chính, camera
autoload/     - singleton: GameManager, TimeManager, SaveManager
data/         - Resource file (.tres): định nghĩa item, crop, tool
assets/       - sprite, audio, font
```

Mỗi feature folder trong `scenes/` chứa cả `.tscn` và `.gd` liên quan đến tính năng đó,
không tách riêng theo loại file.

## Lệnh quan trọng
- Chạy game: mở project trong Godot Editor, nhấn F5 (hoặc F6 cho scene hiện tại)
- Không có build/test command dòng lệnh ở giai đoạn này — verify bằng cách chạy thử trong editor

## Quy ước code
Quy ước chi tiết về GDScript, naming, cấu trúc node/scene nằm trong skill
`godot-gdscript` — Claude tự đọc khi cần viết hoặc sửa code .gd.

## Git workflow
Quy tắc branch, commit message, và phân công ownership file scene nằm trong
skill `git-workflow` — Claude tự đọc khi thực hiện thao tác git.

## Hệ thống farming & bot
Logic xen canh, luân canh, độ phì đất, và cách bot hoạt động nằm trong skill
`farming-system` — Claude tự đọc khi code liên quan đến canh tác hoặc automation.

## Lưu ý quan trọng
- Đây là dự án mới, ưu tiên giữ scope nhỏ (MVP) — không tự ý thêm feature ngoài
  những gì đã thống nhất trong `agent_docs/game-design.md`
- Không commit file `.import` của Godot (đã có trong .gitignore)
- Khi sửa file `.tscn`, kiểm tra phần "scene ownership" trong skill `git-workflow`
  trước để tránh đụng vào scene người khác đang làm
