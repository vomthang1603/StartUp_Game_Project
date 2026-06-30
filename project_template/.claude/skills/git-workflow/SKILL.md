---
name: git-workflow
description: Quy tắc Git workflow cho team 3 người - branch naming, commit message, và phân công ownership file scene. Dùng khi thực hiện thao tác git (commit, branch, merge) hoặc khi cần quyết định ai nên sửa file .tscn nào.
---

# Git Workflow — Team 3 người

## Cấu trúc branch
- `main` — luôn stable, có thể demo được bất cứ lúc nào, không push thẳng vào đây
- `dev` — tích hợp feature của cả team trước khi merge vào main
- `feature/ten-feature` — mỗi người làm branch riêng, merge vào `dev` qua Pull Request

## Quy tắc đặt tên branch
Format: `feature/mo-ta-ngan` hoặc `fix/mo-ta-ngan`, dùng dấu gạch ngang, tiếng Anh không dấu.
Ví dụ: `feature/inventory-system`, `feature/crop-rotation`, `fix/save-load-crash`

## Quy tắc commit message
Dùng prefix để dễ đọc lịch sử commit:
```
feat: thêm player movement 4 hướng
fix: sửa lỗi inventory stack không đúng
art: cập nhật sprite nhân vật idle
chore: cấu hình export preset Windows
refactor: tách logic farming ra khỏi FarmManager
docs: cập nhật CLAUDE.md phần cấu trúc thư mục
```

Quy tắc viết: dòng đầu ngắn gọn (dưới 72 ký tự), thì hiện tại, mô tả "làm gì"
chứ không phải "đã làm gì". Nếu cần giải thích thêm, để dòng trống rồi viết
đoạn mô tả chi tiết bên dưới.

## Phân công ownership file scene (.tscn)
File `.tscn` là text nhưng merge conflict giữa 2 người sửa cùng lúc rất khó
giải quyết thủ công. Quy tắc: trước khi sửa một file `.tscn`, kiểm tra xem
ai đang "sở hữu" nó theo bảng dưới — nếu không phải mình, hỏi trong kênh chat
team trước khi sửa.

| Khu vực | Người phụ trách | File chính |
|---|---|---|
| Player, HUD, Inventory | (điền tên) | `scenes/player/*.tscn`, `scenes/ui/*.tscn` |
| Farming, Bot, World | (điền tên) | `scenes/farming/*.tscn`, `scenes/bot/*.tscn`, `scenes/world/*.tscn` |
| Shop, GameManager | (điền tên) | `scenes/shop/*.tscn`, `autoload/*.gd` |

File `scenes/world/Main.tscn` (scene gốc ghép mọi thứ lại) là shared —
chỉ merge khi cả 2 bên liên quan đồng ý, ưu tiên merge trực tiếp cùng nhau
qua call thay vì để Git tự động merge.

## Quy trình làm việc hàng ngày
```bash
git pull origin dev              # lấy code mới nhất trước khi bắt đầu
git checkout -b feature/ten-xxx  # tạo branch riêng cho việc đang làm
# ... code ...
git add .
git commit -m "feat: mo ta ngan gon"
git push origin feature/ten-xxx
# Tạo Pull Request trên GitHub → người còn lại review → merge vào dev
```

Cuối mỗi ngày làm việc, push code lên branch của mình kể cả chưa xong hẳn —
tránh để code chỉ tồn tại trên máy local quá lâu.

## Khi gặp conflict ở file .tscn
1. Không cố tự resolve bằng tay nếu không chắc — hỏi người sở hữu scene đó trước
2. Nếu bắt buộc phải tự resolve, ưu tiên giữ lại phần thay đổi của node mới thêm,
   tránh xóa nhầm node người khác vừa thêm
3. Sau khi resolve, mở lại scene trong Godot Editor để xác nhận không bị lỗi
   trước khi push tiếp

## Pull Request
- Mỗi PR nên tập trung 1 feature/fix, tránh PR gộp nhiều thay đổi không liên quan
- Trước khi merge vào `dev`, người review nên pull về và chạy thử trong Godot Editor,
  không chỉ đọc code
- Merge vào `main` chỉ làm vào cuối mỗi tuần hoặc trước milestone demo, sau khi
  đã test ổn định trên `dev`
