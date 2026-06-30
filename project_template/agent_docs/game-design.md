# Game Design Reference

Tóm tắt thiết kế gameplay để Claude tham khảo khi code. Bản đầy đủ (lý do
thiết kế, phân tích, resource tham khảo) nằm trong file Word GDD riêng của
team — file này chỉ giữ phần dữ liệu/quy tắc cần khi viết code.

## Core gameplay loop
1. Foraging trong rừng (chặt cây, phá đá, hái cỏ) → bán → mua hạt giống/tool
2. Trồng cây → chăm sóc (tưới, bón) → thu hoạch → bán hoặc chế biến
3. Áp dụng xen canh/luân canh để tối ưu năng suất khi mở rộng đất
4. Mua/mở khóa bot tự động khi trang trại đủ lớn để giảm thao tác lặp lại

## Scope MVP (không tự ý thêm ngoài danh sách này)

### Có trong MVP
- Di chuyển nhân vật 4 hướng, animation idle/walk
- Tilemap rừng: 1 biome, khoảng 20×20 màn hình tile
- Foraging: chặt cây, phá đá, hái cỏ — loot ngẫu nhiên
- Inventory: 8 slot hotbar, stack item cùng loại
- Shop: mua/bán item, cập nhật tiền
- Thời gian: giờ/ngày tăng realtime, ngày kết thúc, 2 mùa đơn giản
- Tool cơ bản: axe, pickaxe — nâng cấp 2 tier
- Farming: 4–6 loại cây, 2–3 cặp xen canh, 1 chỉ số độ phì đất
- Bot: 1 loại duy nhất ở bản đầu (khuyến nghị Bot Tưới Nước), zone-based control
- Save/Load game
- SFX và nhạc nền cơ bản

### Cắt khỏi MVP (không code ở giai đoạn này)
- Farming trồng cây phức tạp hơn (nhiều mùa, nhiều biome)
- NPC với quest line
- Multiplayer
- Bot Xây Dựng, priority list phức tạp cho bot
- Hệ thống dinh dưỡng đất đa chỉ số (N-P-K riêng biệt)

## Ví dụ bảng buff xen canh (placeholder — chỉnh theo balance thực tế)
| Cặp cây | Hiệu ứng |
|---|---|
| Cà chua + Cà rốt | +10% tốc độ lớn cho cả hai |
| Bắp + Đậu + Bí | +15% năng suất nếu trồng đủ 3 loại trong 1 cụm |
| Hoa cúc vạn thọ + rau | Giảm 20% tỉ lệ sâu bệnh xung quanh |
| Hành + cây họ cải | +1 hạt giống rơi thêm khi thu hoạch |

## Nguyên tắc balance cần nhớ khi code
- Bot không bao giờ nhanh/hiệu quả hơn người chơi tự thao tác — chỉ tiết
  kiệm thời gian, không tối đa hóa lợi nhuận
- Mỗi bot nên có chi phí duy trì (tiền hoặc năng lượng) để tránh "spam bot"
- Xen canh/luân canh luôn cho lợi ích cao hơn trồng đơn giản — khuyến khích
  người chơi học cơ chế
