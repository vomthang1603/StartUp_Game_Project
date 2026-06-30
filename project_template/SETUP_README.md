# Setup project — hướng dẫn nhanh

File này hướng dẫn cách dùng bộ khung project vừa giải nén. Có thể xóa
file README này sau khi team đã quen với cấu trúc.

## 1. Đưa vào Git
Giải nén toàn bộ nội dung này vào thư mục project (hoặc dùng làm thư mục
project luôn), sau đó:

```bash
git init
git lfs install
git add .
git commit -m "chore: khoi tao project structure va Claude Code config"
git remote add origin <link-repo-github-cua-ban>
git push -u origin main
```

## 2. Mở bằng Godot
Mở Godot 4.3, chọn "Import", trỏ tới file `project.godot` trong thư mục này.
Đổi tên game thật trong Project Settings (hiện đang để "Ten Game Tam Thoi").

## 3. Dùng Claude Code lần đầu
Mở terminal tại thư mục project, gõ:
```bash
claude
```
Claude Code sẽ tự đọc `CLAUDE.md` ở root. Có thể thử hỏi luôn, ví dụ:
"Tạo scene Player với CharacterBody2D và script di chuyển 4 hướng theo
quy ước trong skill godot-gdscript" — Claude sẽ tự tham khảo skill liên quan.

## 4. Việc cần điền thêm trước khi dùng chính thức
- `CLAUDE.md`: điền tên game thật vào dòng đầu (thay `[Tên game]`)
- `.claude/skills/git-workflow/SKILL.md`: điền tên 3 thành viên vào bảng
  phân công ownership scene
- `project.godot`: đổi `config/name` sang tên game thật

## 5. Cấu trúc thư mục đã tạo sẵn
```
.claude/
  skills/           - 3 skill: godot-gdscript, git-workflow, farming-system
  settings.json     - permission mặc định cho Claude Code
agent_docs/         - tóm tắt GDD và roadmap để Claude tham khảo
scenes/             - tổ chức theo tính năng: player, farming, bot, shop, ui, world
autoload/           - nơi đặt singleton (GameManager, TimeManager, SaveManager)
data/               - Resource (.tres) cho item và crop
assets/             - sprite, audio, font
CLAUDE.md           - bối cảnh dự án, đọc đầu mỗi phiên Claude Code
.gitignore          - đã cấu hình sẵn cho Godot 4
.gitattributes      - đã cấu hình Git LFS cho file binary
```

Các thư mục rỗng có file `.gitkeep` để giữ cấu trúc khi push lên Git — có
thể xóa các file này khi đã có asset/script thật trong từng thư mục.
