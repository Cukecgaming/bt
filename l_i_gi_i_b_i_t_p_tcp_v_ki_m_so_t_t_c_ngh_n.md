# Lời giải bài tập TCP và Kiểm soát tắc nghẽn

## Bài 1 — Tính RTT và thời gian chờ truyền lại

### 1. Tính $\text{EstimatedRTT}$ mới
Công thức cập nhật thời gian khứ hồi ước lượng:
$$\text{EstimatedRTT}_{\text{mới}} = (1 - \alpha) \times \text{EstimatedRTT}_{\text{cũ}} + \alpha \times \text{SampleRTT}_{\text{mới}}$$

Thay số vào công thức:
$$\text{EstimatedRTT}_{\text{mới}} = (1 - 0,125) \times 100 + 0,125 \times 140 = 87,5 + 17,5 = \mathbf{105\text{ ms}}$$

### 2. Tính $\text{TimeoutInterval}$
Công thức tính khoảng thời gian chờ truyền lại:
$$\text{TimeoutInterval} = \text{EstimatedRTT}_{\text{mới}} + 4 \times \text{DevRTT}$$

Thay số vào công thức:
$$\text{TimeoutInterval} = 105 + 4 \times 10 = 105 + 40 = \mathbf{145\text{ ms}}$$

### 3. Vấn đề xảy ra nếu đặt timeout chỉ $80\text{ ms}$
Mức $80\text{ ms}$ nhỏ hơn cả thời gian khứ hồi trung bình ($\text{EstimatedRTT} = 105\text{ ms}$). Do đó, bộ đếm thời gian sẽ hết hạn **sớm** trước khi gói xác nhận (`ACK`) từ bên nhận kịp quay về, dẫn đến:
* **Truyền lại không cần thiết** (spurious retransmission), gây lãng phí băng thông và tăng tắc nghẽn mạng.
* **Suy giảm hiệu năng:** TCP hiểu nhầm là mạng đang nghẽn nên tự động giảm cửa sổ tắc nghẽn (`cwnd`), kéo giảm tốc độ truyền dữ liệu.

---

## Bài 2 — Giảm cửa sổ khi có dấu hiệu tắc nghẽn

**Đổi đơn vị:**
* $\text{RTT} = 100\text{ ms} = 0,1\text{ s}$
* $\text{MSS} = 1.000\text{ byte}$

### 1. Trước khi giảm cửa sổ (khi nhận 3 ACK trùng)
* **Kích thước cửa sổ tắc nghẽn:** 
  $$\text{cwnd} = 8\text{ MSS} = 8 \times 1.000 = \mathbf{8.000\text{ byte}}$$
* **Tốc độ gửi xấp xỉ ($\text{Rate} \approx \frac{\text{cwnd}}{\text{RTT}}$):**
  * Tính theo byte/giây: $\frac{8.000\text{ byte}}{0,1\text{ s}} = \mathbf{80.000\text{ byte/s}}$ ($80\text{ KB/s}$)
  * Tính theo bit/giây: $\frac{8.000 \times 8\text{ bit}}{0,1\text{ s}} = \mathbf{640.000\text{ bps}}$ ($640\text{ kbps}$)

### 2. Sau khi giảm cửa sổ (giảm $\text{cwnd}$ còn một nửa)
* **Kích thước cửa sổ tắc nghẽn:** 
  $$\text{cwnd}_{\text{mới}} = \frac{8}{2} = \mathbf{4\text{ MSS}} = \mathbf{4.000\text{ byte}}$$
* **Tốc độ gửi xấp xỉ:**
  * Tính theo byte/giây: $\frac{4.000\text{ byte}}{0,1\text{ s}} = \mathbf{40.000\text{ byte/s}}$ ($40\text{ KB/s}$)
  * Tính theo bit/giây: $\frac{4.000 \times 8\text{ bit}}{0,1\text{ s}} = \mathbf{320.000\text{ bps}}$ ($320\text{ kbps}$)

---

## Bài 3 — Hai máy cùng làm router quá tải

### 1. Tổng tốc độ đến có vượt khả năng đường ra không?
* **Có.** Tổng tốc độ dữ liệu đổ vào router từ hai máy là $8 + 8 = \mathbf{16\text{ Mbps}}$, vượt quá khả năng truyền của đường ra ($10\text{ Mbps}$) là **$6\text{ Mbps}$** ($16\text{ Mbps} > 10\text{ Mbps}$).

### 2. Nếu tình trạng kéo dài, hàng đợi và RTT sẽ thay đổi thế nào?
* **Hàng đợi (Buffer) của router:** Dữ liệu dư thừa ($6\text{ Mbps}$) tích tụ liên tục làm chiều dài hàng đợi **tăng dần lên cho đến khi đầy tràn**. Khi bộ đệm đầy, router buộc phải **đánh rơi gói tin (packet loss)** đến sau.
* **Thời gian khứ hồi (RTT):** Độ trễ xếp hàng ($\text{queuing delay}$) tăng vọt theo độ dài hàng đợi, khiến **RTT tăng mạnh và dao động lớn** (jitter cao) cho tới khi gói tin bắt đầu bị mất hoặc có cơ chế điều tiết tốc độ.

### 3. Đề xuất cách xử lý trước mắt và lâu dài
* **Trước mắt:**
  * Áp dụng cơ chế kiểm soát tắc nghẽn ở tầng giao vận (như TCP tự động giảm cửa sổ `cwnd` khi phát hiện mất gói/tăng RTT) hoặc bật **QoS / giới hạn băng thông (Rate Limiting)** trên router để chia lại tốc độ gửi tối đa cho mỗi máy (ví dụ giới hạn PC-A và PC-B mỗi máy tối đa $5\text{ Mbps}$).
  * Sử dụng các thuật toán quản lý hàng đợi chủ động (như **RED** — Random Early Detection hoặc **FQ-CoDel**) để cảnh báo sớm cho bên gửi giảm tốc độ trước khi bộ đệm bị tràn hoàn toàn.
* **Lâu dài:**
  * **Nâng cấp băng thông** đường truyền ra của router (ví dụ nâng lên đường truyền $\ge 20\text{ Mbps}$ hoặc $100\text{ Mbps}$ để đáp ứng đủ tổng lưu lượng đỉnh).
  * **Phân tải / Cân bằng tải (Load Balancing):** Bổ sung thêm đường truyền dự phòng hoặc định tuyến lưu lượng của một trong hai máy qua tuyến đường khác để giảm tải cho cổng ra hiện tại.