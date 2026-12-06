---
title: VegaMDA
summary: "Nền tảng giám sát hàng hải dùng AI: theo dõi tàu thuyền gần thời gian thực từ nhiều nguồn dữ liệu để nắm tình hình trên biển."
date: 2023-10-01
role: Giao diện & tích hợp hệ thống
status: Nominal
kind: product
visual: maritime
capabilities:
  - title: Theo dõi tàu gần thời gian thực
    text: Nhận dạng từng con tàu, kèm thông số kỹ thuật, trạng thái hành trình và vết di chuyển trước đó.
  - title: Phát hiện tàu trên ảnh vệ tinh
    text: AI tự phát hiện và phân loại tàu trên ảnh vệ tinh quang học và radar (SAR) độ phân giải cao, kể cả tàu không phát tín hiệu và khi thời tiết xấu.
  - title: Phân tích hành vi tàu
    text: Chỉ ra các kiểu hoạt động đáng ngờ như lảng vảng tại chỗ hay tín hiệu AIS giả mạo, và cảnh báo khi tàu đi lệch tuyến.
  - title: Giám sát vùng trọng điểm
    text: Người dùng tự khoanh vùng quan tâm, rồi phát lại lịch sử để so hoạt động hiện tại với nền trước đó.
  - title: Dự báo quỹ đạo tàu
    text: Dùng dữ liệu nhiều năm để tìm ra xu hướng hành vi và đưa ra dự báo.
  - title: Lập báo cáo tự động
    text: Tự thu nhận, xử lý và phân tích dữ liệu đa nguồn theo chu kỳ. Các sự kiện hàng hải đáng chú ý được gom thành một dòng thời gian.
contributions:
  - title: Toàn bộ giao diện
    text: Mình làm toàn bộ giao diện của VegaMDA, tức mọi màn hình người dùng dùng để theo dõi tàu và đọc kết quả phân tích.
  - title: Kết nối giao diện và backend
    text: Mình nối giao diện với các dịch vụ backend, để dữ liệu tàu và kết quả phân tích lên được màn hình người dùng.
  - title: Xác thực và phân quyền
    text: Mình làm phần đăng nhập và phân quyền, quyết định ai được vào hệ thống, vào rồi được xem và làm những gì.
  - title: Kiểm tra, chỉnh sửa backend
    text: Mình kiểm tra các dịch vụ backend và chỉnh sửa những chỗ cần sửa.
tags:
  - Giám sát hàng hải
  - Theo dõi tàu thuyền
  - Phân tích AI
cover: ''
coverAlt: ''
gallery: []
links:
  - label: Mở trang VegaMDA
    url: https://vegacosmos.com/vega-maritime-domain-awareness
featured: false
draft: false
---

VegaMDA là viết tắt của Vega Maritime Domain Awareness, nền tảng giám sát hàng hải dùng AI của VegaCosmos. VegaMDA ghép nhiều nguồn dữ liệu, gồm tín hiệu AIS do tàu phát ra và ảnh vệ tinh, để theo dõi tàu thuyền gần thời gian thực và giúp người dùng nắm tình hình trên biển.

Theo trang giới thiệu sản phẩm, VegaMDA theo dõi hơn 250.000 tàu, vùng quan tâm đã đo rộng 3,6 triệu km², và việc giám sát chạy 24/7 trên toàn cầu.

VegaMDA nhìn được cả những con tàu đã tắt thiết bị phát tín hiệu. Tàu không phát AIS vẫn hiện trên ảnh vệ tinh, và hệ thống đối chiếu hai nguồn với nhau để tìm ra chúng.

Trang sản phẩm cũng nhắc tới bước tiếp theo là Geo-AI Agent: người dùng hỏi bằng ngôn ngữ tự nhiên thay cho các bộ lọc phức tạp. VegaMDA nằm trong nhóm giải pháp theo yêu cầu của [GEOHUB](/space/geohub).
