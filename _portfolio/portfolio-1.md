---
title: "Hệ thống theo dõi nhiệt độ LM35"
excerpt: "Dự án Arduino đo nhiệt độ 3 kênh kết hợp ứng dụng C#."
collection: portfolio
---

Dự án ứng dụng vi điều khiển Arduino và cảm biến nhiệt độ LM35 để giám sát nhiệt độ môi trường. 
Dữ liệu được đọc liên tục từ 3 kênh (A0, A1, A2) và gửi lên máy tính qua giao tiếp Serial dưới dạng chuẩn CSV để dễ dàng theo dõi và xử lý.

**Các tính năng chính:**
* Đọc và chuyển đổi dữ liệu nhiệt độ đồng thời từ 3 cảm biến.
* Giao diện trực quan vẽ đồ thị nhiệt độ theo thời gian thực (viết bằng C# Windows Forms).

[🔗 Xem toàn bộ mã nguồn và cấu trúc thư mục của dự án trên GitHub tại đây](https://github.com/taminhquan-iot/Arduino_LM35_TempMonitor)