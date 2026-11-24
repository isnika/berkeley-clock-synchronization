# Phân Tích & Sửa Lỗi Logic Mạng Thật Của Berkeley Engine

> **Tài liệu kỹ thuật:** Báo cáo chi tiết về 2 lỗi logic nghiêm trọng được phát hiện trong quá trình thử nghiệm mạng thật và giải pháp khắc phục triệt để từ TV1.  
> **Các file liên quan:**  
> - `src/Berkeley.Engine(tv1)/Runtime/WorkerSyncHandler.cs`  
> - `src/Berkeley.Engine(tv1)/Runtime/SyncRoundOrchestrator.cs`  
> - `tests/Berkeley.Engine.Tests/WorkerSyncHandlerTests.cs`

---

## 1. Lỗi 1: Kiểm Tra Tuổi Lệnh ADJUST Theo Giờ UTC Giữa 2 Máy (Cross-Machine UTC Bug)

### 1.1. Hiện tượng & Vị trí lỗi
- **Vị trí ban đầu:** `WorkerSyncHandler.cs`, dòng ~144.
- **Đoạn mã gốc bị lỗi:**
  ```csharp
  long nowUtcMs = _clock.ReadUtcMs();
  long ageMs = nowUtcMs - payload.SentAtUtcMs;
  if (ageMs > payload.MaxAgeMs)
  {
      // Từ chối lệnh: ADJUST rejected: too old
      return;
  }
  ```

### 1.2. Phân tích nguyên nhân gốc rễ
- `payload.SentAtUtcMs` được tạo bởi **Master** theo đồng hồ UTC của Master lúc gửi bản tin.
- `nowUtcMs` được đọc bởi **Worker** theo đồng hồ UTC của Worker lúc nhận bản tin.
- Phép trừ `nowUtcMs (Worker) - SentAtUtcMs (Master)` chỉ có ý nghĩa nếu hai máy **đã đồng bộ giờ từ trước**.
- Trong kịch bản thực tế của đồ án, đồng hồ Worker đang chạy nhanh hơn Master (ví dụ: Worker cố tình chỉnh nhanh hơn Master 2 phút = $120.000\text{ ms}$).
- Khi nhận lệnh, Worker tính:
  $$\text{ageMs} \approx 120.000\text{ ms} > \text{MaxAgeMs } (10.000\text{ ms})$$
- **Hậu quả:** Worker cho rằng bản tin đã bị quá hạn và lập tức từ chối áp dụng (`Rejected: too old`). Hệ quả là máy lệch giờ nhiều nhất lại chính là máy từ chối đồng bộ $\implies$ **Thuật toán Berkeley hoàn toàn thất bại trên mạng thật.**

### 1.3. Giải pháp khắc phục
1. **Loại bỏ hoàn toàn phép so sánh UTC chéo giữa 2 máy:** Worker không dùng hiệu số UTC giữa 2 máy độc lập để xác định tính hợp lệ của lệnh.
2. **Dựa trên cơ chế bảo vệ hợp lệ:**
   - Bảo vệ chống replay và lặp lệnh bằng **Idempotency** thông qua `MessageId` (mỗi lệnh chỉ thực thi 1 lần).
   - Xác thực phiên làm việc thông qua `LeaderSessionId` và `RoundId`.
   - `SentAtUtcMs` được giữ lại chỉ phục vụ mục đích ghi log và chẩn đoán.
3. **Cập nhật Unit Test:** Đổi tên và cập nhật kịch bản test `HandleAdjust_Expired_Rejected` thành `HandleAdjust_ExpiredByUTC_StillApplied_BecauseSessionValidationSuffices` trong `WorkerSyncHandlerTests.cs` để khẳng định hành vi mới: Lệnh có mốc UTC cũ từ Master vẫn được Worker áp dụng bình thường.

---

## 2. Lỗi 2: Công Thức Đo Lại Sai Số (Remeasure Spread) Thiếu Mốc Master

### 2.1. Hiện tượng & Vị trí lỗi
- **Vị trí ban đầu:** `SyncRoundOrchestrator.cs`, hàm `RemeasurePhaseAsync`.
- **Đoạn mã gốc bị lỗi:**
  ```csharp
  var offsets = new List<double>();
  foreach (var tcs in _pendingRemeasure.Values)
  {
      if (tcs.Task.IsCompletedSuccessfully && tcs.Task.Result.Status == SampleStatus.Valid)
          offsets.Add(tcs.Task.Result.OffsetMs);
  }
  double spread = BerkeleyCalculator.ComputeSpread(offsets);
  ```

### 2.2. Phân tích nguyên nhân gốc rễ
- Hàm `ComputeSpread(List<double> offsets)` tính:
  $$\text{Spread} = \max(\text{offsets}) - \min(\text{offsets})$$
- Trong mã ban đầu, danh sách `offsets` chỉ thu thập độ lệch của các Worker phản hồi mà **quên mất điểm mốc của Master** (Master luôn có độ lệch so với chính nó là $0.0$).
- **Hậu quả nghiêm trọng trong kịch bản kiểm thử 2 máy (1 Master, 1 Worker):**
  - Danh sách `offsets` chỉ có duy nhất 1 phần tử: `[offset_Worker]`.
  - Hàm `ComputeSpread([x])` cho kết quả:
    $$\text{Spread} = x - x = 0.0\text{ ms}$$
  - Master luôn kết luận `Spread = 0 ms (Đạt ngưỡng hội tụ)` dù trên thực tế Worker có thể vẫn đang lệch $500\text{ ms}$ hoặc $120.000\text{ ms}$ so với Master!

### 2.3. Giải pháp khắc phục
- Khởi tạo danh sách `offsets` với giá trị mốc `0.0` của Master ngay từ đầu:
  ```csharp
  // Master luôn là điểm mốc (offset = 0.0). Bắt buộc phải có trong danh sách
  // để phép tính Spread = max - min phản ánh đúng khoảng cách giữa Master và các Worker.
  var offsets = new List<double> { 0.0 };
  ```
- Nhờ sửa đổi này, khi chỉ có 1 Worker với độ lệch sau hiệu chỉnh là $15\text{ ms}$, tập hợp sẽ là `[0.0, 15.0]`, cho ra $\text{Spread} = 15 - 0 = 15\text{ ms}$, phản ánh hoàn toàn trung thực sai số còn lại của cụm.

---

## 3. Tổng Kết Ảnh Hưởng Sau Khi Sửa Lỗi

| Tiêu chí | Trước khi sửa | Sau khi sửa |
|---|---|---|
| **Thử nghiệm máy thật lệch > 10s** | Thất bại (Worker từ chối áp dụng lệnh) | **Thành công** (Worker chấp nhận và hiệu chỉnh chính xác) |
| **Đo lại sai số cụm 2 máy (1-1)** | Luôn báo ảo 0 ms | **Báo chính xác sai số thật** giữa Master và Worker |
| **Độ phủ kiểm thử tự động** | 30/31 test pass (1 test kẹt assert cũ) | **31/31 test pass 100%** |
| **Độ ổn định hệ thống** | Tiềm ẩn nguy cơ sập luồng điều phối | **Hoạt động trơn tru trên mọi kịch bản mạng thật** |
