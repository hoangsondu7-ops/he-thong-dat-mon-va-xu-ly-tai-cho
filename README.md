# Hệ Thống Đặt Món và Xử Lý Tại Bếp

## 1. Kiến trúc hệ thống phân tán (.NET 10 + RabbitMQ + SignalR + Docker)
- **OrderService (`src/OrderService`, port `5001`)**: `.NET 10 Minimal API` cung cấp các endpoint `POST /orders`, `GET /orders`, `GET /orders/{id}`, `PATCH /orders/{id}/status`, đẩy sự kiện `OrderCreatedEvent` vào RabbitMQ durable queue.
- **KitchenWorker (`src/KitchenWorker`)**: `.NET 10 Worker Service` tiêu thụ message từ RabbitMQ với `Manual ACK` (`autoAck: false`), đảm bảo **chịu lỗi (Fault Tolerance)** — khi KitchenWorker tạm dừng, đơn mới vẫn lưu bền vững trong hàng đợi và tự động xử lý tiếp khi khôi phục.
- **NotificationService (`src/NotificationService`, port `5002`)**: `.NET 10 SignalR Hub` (`/hubs/orders`) phát thông báo trạng thái đơn (`Pending` → `Preparing` → `Ready` / `Cancelled`) thời gian thực xuống trình duyệt.
- **Giao diện Web 3D (`web/index.html`, port `8080`)**:
  - Trưng bày **10 món ăn đứng thẳng xếp trên cùng 1 hàng** trên mặt quầy đá bóng có phản chiếu.
  - **Hiệu ứng rút ảnh món ăn** lên sân khấu trung tâm và **xoay 3D chân thực 360°** (có quán tính, độ dày đa lớp, ánh sáng phản chiếu theo góc nghiêng, lật mặt sau xem nguyên liệu, dinh dưỡng, quy trình bếp).
  - **Màn hình Bếp 3D (KDS)** đồng bộ real-time, tra cứu đơn hàng và bảng mô phỏng kiến trúc phân tán & chịu lỗi.

## 2. Cách chạy nhanh
### Cách A: Mở trực tiếp giao diện Web 3D (không cần cài đặt)
Mở tệp `web/index.html` trực tiếp bằng trình duyệt (Chrome, Edge, Safari, Firefox). Ứng dụng tự động chạy chế độ mô phỏng phân tán đầy đủ ngay trên trình duyệt.

### Cách B: Chạy toàn bộ Microservices bằng Docker
```bash
docker compose up --build
```
- Giao diện Web (Hệ Thống Đặt Món và Xử Lý Tại Bếp): `http://localhost:8080`
- OrderService API: `http://localhost:5001/orders`
- NotificationService SignalR Hub: `http://localhost:5002/hubs/orders`
- RabbitMQ Management UI: `http://localhost:15672` (tài khoản `guest` / `guest`)

## 3. Kiểm thử khả năng chịu lỗi (Fault Tolerance)
```bash
# Tạm dừng KitchenWorker
docker compose stop kitchen-worker
# Đặt thêm 2-3 đơn từ giao diện Web (đơn sẽ nằm ở trạng thái Pending trong RabbitMQ)
# Khôi phục KitchenWorker — toàn bộ đơn trong hàng đợi sẽ tự động được xử lý tiếp
docker compose start kitchen-worker
```
