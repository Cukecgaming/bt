Bài 1
1. Tính EstimatedRTT mới:
EstimatedRTT_mới = (1 - α) * EstimatedRTT_cũ + α * SampleRTT_mới
EstimatedRTT_mới = (1 - 0,125) * 100 + 0,125 * 140 = 87,5 + 17,5 = 105 ms

2. Tính TimeoutInterval:
TimeoutInterval = EstimatedRTT_mới + 4 * DevRTT
TimeoutInterval = 105 + 4 * 10 = 105 + 40 = 145 ms

3. Nếu đặt timeout chỉ 80 ms, vấn đề gì có thể xảy ra?
Mức 80 ms nhỏ hơn cả thời gian khứ hồi trung bình (EstimatedRTT = 105 ms). Do đó, bộ đếm thời gian sẽ hết hạn sớm trước khi gói xác nhận (ACK) từ bên nhận kịp quay về, dẫn đến truyền lại không cần thiết (spurious retransmission), gây lãng phí băng thông, tăng tắc nghẽn mạng và làm TCP hiểu nhầm là mạng đang nghẽn nên tự động giảm cửa sổ gửi (cwnd), kéo giảm hiệu năng truyền dữ liệu.


Bài 2 — Giảm cửa sổ khi có dấu hiệu tắc nghẽn

Đổi đơn vị: RTT = 100 ms = 0,1 s; MSS = 1.000 byte.

1. Trước khi giảm cửa sổ (khi nhận 3 ACK trùng):
- Kích thước cửa sổ tắc nghẽn: cwnd = 8 MSS = 8 * 1.000 = 8.000 byte
- Tốc độ gửi xấp xỉ (Rate ≈ cwnd / RTT):
   Tính theo byte/giây: 8.000 byte / 0,1 s = 80.000 byte/s (80 KB/s)
   Tính theo bit/giây: (8.000 * 8 bit) / 0,1 s = 640.000 bps (640 kbps)

2. Sau khi giảm cửa sổ (giảm cwnd còn một nửa):
- Kích thước cửa sổ tắc nghẽn: cwnd_mới = 8 / 2 = 4 MSS = 4.000 byte
- Tốc độ gửi xấp xỉ:
  + Tính theo byte/giây: 4.000 byte / 0,1 s = 40.000 byte/s (40 KB/s)
  + Tính theo bit/giây: (4.000 * 8 bit) / 0,1 s = 320.000 bps (320 kbps)

--------------------------------------------------

Bài 3 — Hai máy cùng làm router quá tải

1. Tổng tốc độ đến có vượt khả năng đường ra không?
Có. Tổng tốc độ dữ liệu đổ vào router từ hai máy là 8 + 8 = 16 Mbps, vượt quá khả năng truyền của đường ra (10 Mbps) là 6 Mbps (16 Mbps > 10 Mbps).

2. Nếu tình trạng kéo dài, hàng đợi và RTT sẽ thay đổi thế nào?
- Hàng đợi (Buffer) của router: Dữ liệu dư thừa (6 Mbps) tích tụ liên tục làm chiều dài hàng đợi tăng dần lên cho đến khi đầy tràn. Khi bộ đệm đầy, router buộc phải đánh rơi gói tin (packet loss) đến sau.
- Thời gian khứ hồi (RTT): Độ trễ xếp hàng (queuing delay) tăng vọt theo độ dài hàng đợi, khiến RTT tăng mạnh và dao động lớn (jitter cao) cho tới khi gói tin bắt đầu bị mất hoặc có cơ chế điều tiết tốc độ.

3. Đề xuất cách xử lý trước mắt và lâu dài:
- Trước mắt:
   Áp dụng cơ chế kiểm soát tắc nghẽn ở tầng giao vận (như TCP tự động giảm cửa sổ cwnd khi phát hiện mất gói/tăng RTT) hoặc bật QoS / giới hạn băng thông (Rate Limiting) trên router để chia lại tốc độ gửi tối đa cho mỗi máy (ví dụ giới hạn PC-A và PC-B mỗi máy tối đa 5 Mbps).
   Sử dụng các thuật toán quản lý hàng đợi chủ động (như RED — Random Early Detection hoặc FQ-CoDel) để cảnh báo sớm cho bên gửi giảm tốc độ trước khi bộ đệm bị tràn hoàn toàn.
- Lâu dài:
   Nâng cấp băng thông đường truyền ra của router (ví dụ nâng lên đường truyền >= 20 Mbps hoặc 100 Mbps để đáp ứng đủ tổng lưu lượng đỉnh).
   Phân tải / Cân bằng tải (Load Balancing): Bổ sung thêm đường truyền dự phòng hoặc định tuyến lưu lượng của một trong hai máy qua tuyến đường khác để giảm tải cho cổng ra hiện tại.
