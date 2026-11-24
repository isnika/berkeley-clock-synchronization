# Thuật Toán & Công Thức Tính Toán Berkeley

> **Tài liệu kỹ thuật:** Phục vụ nhóm báo cáo trích xuất nội dung giải thuật, công thức toán học và ví dụ tính toán.  
> **Module thực thi:** `src/Berkeley.Engine(tv1)/Synchronization/BerkeleyCalculator.cs`

---

## 1. Nguyên Lý Thuật Toán Berkeley

Thuật toán Berkeley là giải thuật đồng bộ đồng hồ phân tán theo giải pháp **tập trung (centralized)**:
1. Một nút điều phối được chọn làm **Master** (thông qua thuật toán Bully).
2. Master định kỳ thăm dò thời gian của tất cả các nút con (**Worker**).
3. Sử dụng phép đo 4 mốc thời gian ($t_1, t_2, t_3, t_4$) để ước lượng độ lệch thời gian (Offset) và độ trễ khứ hồi (RTT) giữa Master và từng Worker, loại trừ độ trễ đường truyền mạng.
4. Master tính toán thời gian trung bình của cả cụm (bao gồm chính Master).
5. Master gửi cho từng Worker một lượng **hiệu chỉnh (Adjustment)** riêng biệt để đưa đồng hồ toàn bộ các máy về cùng một thời gian chung. Đồng thời, Master cũng tự hiệu chỉnh chính mình.

---

## 2. Giao Thức Lấy Mẫu 4 Mốc Thời Gian

Quá trình trao đổi bản tin giữa Master và Worker $i$:

```
Master                                              Worker i
  │                                                    │
t1├────────────── TIME_REQUEST(t1) ───────────────────►│
  │                                                    │t2
  │                                                    │t3
  │◄───────── TIME_RESPONSE(t1, t2, t3) ───────────────┤
t4│                                                    │
  ▼                                                    ▼
```

### Ý nghĩa 4 mốc thời gian:
- $t_1$: Thời điểm Master gửi bản tin `TIME_REQUEST` (ghi nhận theo đồng hồ UTC của Master).
- $t_2$: Thời điểm Worker nhận được `TIME_REQUEST` (ghi nhận ngay lập tức theo đồng hồ UTC của Worker để giảm thiểu sai số).
- $t_3$: Thời điểm Worker gửi bản tin phản hồi `TIME_RESPONSE` (ghi nhận ngay trước khi đẩy vào socket TCP).
- $t_4$: Thời điểm Master nhận được bản tin `TIME_RESPONSE` (ghi nhận theo đồng hồ UTC của Master).

---

## 3. Các Công Thức Toán Học Cốt Lõi

### 3.1. Độ trễ mạng khứ hồi (Round-Trip Time - RTT)

Giả sử thời gian truyền trên mạng theo 2 chiều lượt đi và lượt về là đối xứng:

$$RTT_i = (t_4 - t_1) - (t_3 - t_2)$$

Trong đó:
- $(t_4 - t_1)$ là tổng thời gian đo bởi Master từ lúc phát yêu cầu đến lúc nhận phản hồi.
- $(t_3 - t_2)$ là thời gian lưu trú (dwell time) xử lý nội bộ tại máy Worker.

### 3.2. Độ lệch thời gian (Offset)

Độ lệch thời gian của Worker $i$ so với Master:

$$d_i = \frac{(t_2 - t_1) + (t_3 - t_4)}{2}$$

**Quy ước dấu:**
- $d_i > 0$: Đồng hồ Worker chạy **nhanh hơn** Master $d_i$ mili-giây.
- $d_i < 0$: Đồng hồ Worker chạy **chậm hơn** Master $|d_i|$ mili-giây.
- $d_i = 0$: Hai đồng hồ hoàn toàn đồng bộ với nhau.

### 3.3. Kiểm tra tính hợp lệ của mẫu đo (Sample Validation)

Một mẫu đo từ Worker $i$ bị Master loại bỏ nếu vi phạm một trong các điều kiện:
- **Sai phiên vòng đo:** $\text{RoundId} \neq \text{CurrentRoundId}$.
- **RTT âm ($RTT < 0$):** Do lỗi ghi nhận thời gian bất thường hoặc nhảy giờ hệ thống.
- **RTT quá lớn ($RTT > \text{MaxRttMs}$):** Nghẽn mạng đột biến làm sai số ước lượng tăng cao.
- **Tuổi mẫu quá hạn ($\text{Age} > \text{SampleMaxAgeMs}$):** Bản tin đến trễ quá thời gian chờ cho phép.

### 3.4. Tính độ lệch trung bình toàn cụm ($d_{\text{avg}}$)

Khác với giao thức NTP lấy thời gian của máy chủ làm chuẩn, thuật toán Berkeley đưa đồng hồ của toàn bộ hệ thống về giá trị trung bình cộng.

> **Đặc biệt quan trọng:** Master tham gia vào cụm với tư cách một nút có độ lệch bằng $0$ ($d_M = 0$).

Nếu có $N$ mẫu Worker hợp lệ:

$$d_{\text{avg}} = \frac{\sum_{i=1}^{N} d_i + d_M}{N + 1} = \frac{\sum_{i=1}^{N} d_i}{N + 1}$$

### 3.5. Tính lượng hiệu chỉnh (Adjustment Step)

Lượng thời gian cần cộng vào đồng hồ của từng máy:
- Đối với Worker $i$:
  $$a_i = d_{\text{avg}} - d_i$$
- Đối với Master:
  $$a_M = d_{\text{avg}} - d_M = d_{\text{avg}}$$

**Quy ước hiệu chỉnh:**
- $a > 0$: Chỉnh đồng hồ **tiến lên** (cộng thêm thời gian).
- $a < 0$: Chỉnh đồng hồ **lùi lại** (trừ bớt thời gian).

### 3.6. Độ trải đồng hồ (Clock Spread) sau đồng bộ

Để đánh giá mức độ hội tụ của toàn cụm, Master thực hiện pha đo lại (Remeasure) để tính độ trải:

$$\text{Spread} = \max_{j} \{ d'_j \} - \min_{j} \{ d'_j \}$$

Trong đó tập hợp $\{ d'_j \}$ gồm độ lệch đo lại của tất cả Worker hợp lệ **và mốc $0.0$ của Master**. Nếu $\text{Spread} < \text{Ngưỡng cho phép}$ (ví dụ $10\text{ ms}$ hoặc cấu hình hệ thống), cụm được kết luận là đã hội tụ thành công.

---

## 4. Ví Dụ Tính Toán Minh Họa (Cụm 6 Máy)

Giả sử cụm gồm 1 Master và 5 Worker ($W_1, W_2, W_3, W_4, W_5$).

### Dữ liệu ban đầu:
- Master ($M$): Đồng hồ mốc $d_M = 0\text{ ms}$ (lúc 10:10:00).
- Worker 1 ($W_1$): Chậm 10 phút $\implies d_1 = -600.000\text{ ms}$ (10:00:00).
- Worker 2 ($W_2$): Chậm 8 phút $\implies d_2 = -480.000\text{ ms}$ (10:02:00).
- Worker 3 ($W_3$): Chậm 6 phút $\implies d_3 = -360.000\text{ ms}$ (10:04:00).
- Worker 4 ($W_4$): Chậm 4 phút $\implies d_4 = -240.000\text{ ms}$ (10:06:00).
- Worker 5 ($W_5$): Chậm 2 phút $\implies d_5 = -120.000\text{ ms}$ (10:08:00).

### Bước 1: Tính trung bình cụm ($d_{\text{avg}}$)
Tổng số máy $K = 5 + 1 = 6$.

$$d_{\text{avg}} = \frac{(-600.000) + (-480.000) + (-360.000) + (-240.000) + (-120.000) + 0}{6} = \frac{-1.800.000}{6} = -300.000\text{ ms}\text{ (-5 phút)}$$

Giờ trung bình toàn cụm hội tụ về: **10:05:00**.

### Bước 2: Mức hiệu chỉnh gửi cho từng nút

| Nút | Giờ ban đầu | Offset $d_i$ | Công thức $a_i = d_{\text{avg}} - d_i$ | Mức hiệu chỉnh $a_i$ | Giờ sau khi chỉnh |
|---|:---:|:---:|:---:|:---:|:---:|
| **Master** | 10:10:00 | $0\text{ ms}$ | $-300.000 - 0$ | **$-300.000\text{ ms}$ (-5 phút)** | **10:05:00** |
| **Worker 1** | 10:00:00 | $-600.000\text{ ms}$ | $-300.000 - (-600.000)$ | **$+300.000\text{ ms}$ (+5 phút)** | **10:05:00** |
| **Worker 2** | 10:02:00 | $-480.000\text{ ms}$ | $-300.000 - (-480.000)$ | **$+180.000\text{ ms}$ (+3 phút)** | **10:05:00** |
| **Worker 3** | 10:04:00 | $-360.000\text{ ms}$ | $-300.000 - (-360.000)$ | **$+60.000\text{ ms}$ (+1 phút)** | **10:05:00** |
| **Worker 4** | 10:06:00 | $-240.000\text{ ms}$ | $-300.000 - (-240.000)$ | **$-60.000\text{ ms}$ (-1 phút)** | **10:05:00** |
| **Worker 5** | 10:08:00 | $-120.000\text{ ms}$ | $-300.000 - (-120.000)$ | **$-180.000\text{ ms}$ (-3 phút)** | **10:05:00** |

> **Kết quả:** Sau một vòng hiệu chỉnh, tất cả 6 máy đều đạt giờ chính xác 10:05:00. Độ lệch giữa các máy bằng 0.
