# Báo cáo chủ đề: Gửi dữ liệu qua AMQP trong IoT

## 1. Giới thiệu

Hệ thống này gồm hai phần:

- Thiết bị gửi dữ liệu cảm biến lên hàng đợi (Producer).
- Thiết bị hoặc dịch vụ nhận và xử lý dữ liệu từ hàng đợi (Consumer).

## 2. Quy trình hoạt động

1. Thiết bị gửi dữ liệu cảm biến (nhiệt độ, độ ẩm) lên hàng đợi AMQP.
2. Dữ liệu được truyền đi dưới dạng bản tin JSON.
3. Dịch vụ nhận dữ liệu từ hàng đợi, giải mã và hiển thị thông tin cảm biến.

## 3. Hướng dẫn sử dụng

1. Cài đặt thư viện cần thiết:
   ```
   pip install pika
   ```
2. Chạy file gửi dữ liệu:
   ```
   python producer.py
   ```
3. Chạy file nhận dữ liệu:
   ```
   python consumer.py
   ```

## 4. Kết quả

Kết quả thực hiện được trình bày chi tiết trong báo cáo HW3.docx nằm trong thư mục dự án này.

## 5. Ứng dụng

Giải pháp này phù hợp cho việc truyền nhận dữ liệu cảm biến trong các hệ thống IoT, giúp thu thập và xử lý dữ liệu một cách an toàn và hiệu quả.
