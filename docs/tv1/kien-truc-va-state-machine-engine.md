# Kiến Trúc & State Machine Của Berkeley Engine

> **Tài liệu kỹ thuật:** Phục vụ nhóm báo cáo trình bày kiến trúc phân tầng, máy trạng thái (state machine) và cơ chế chống lỗi.  
> **Module thực thi:** `src/Berkeley.Engine(tv1)/Runtime/`

---

## 1. Kiến Trúc Nội Bộ Module TV1

Module `Berkeley.Engine(tv1)` được cấu trúc thành 3 nhóm thành phần chính:

```
src/Berkeley.Engine(tv1)/
├── Synchronization/
│   └── BerkeleyCalculator.cs     ← Lõi toán học thuần túy (Pure Functions)
├── Clocks/
│   ├── ISystemClock.cs           ← Interface trừu tượng hóa đồng hồ
│   ├── WindowsClock.cs           ← P/Invoke SetSystemTime (giờ Windows thật)
│   └── FakeClock.cs              ← Đồng hồ ảo điều khiển được (phục vụ Unit Test)
└── Runtime/
    ├── SyncRoundOrchestrator.cs  ← State machine điều phối vòng (phía Master)
    ├── WorkerSyncHandler.cs      ← Xử lý yêu cầu đo và lệnh hiệu chỉnh (phía Worker)
    └── NodeApplication.cs        ← Facade API quản trị vòng đời Node (cho GUI TV3)
```

---

## 2. Máy Trạng Thái Điều Phối Vòng (SyncRoundOrchestrator)

Quá trình đồng bộ diễn ra qua **State Machine 4 pha** được quản lý chặt chẽ trên nút Master:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Measuring : RunRoundAsync()
    Measuring --> Adjusting : Thu thập đủ mẫu / Hết timeout mẫu
    Measuring --> Failed : Không có mẫu hợp lệ
    Adjusting --> Verifying : Master & Workers áp dụng xong Step
    Verifying --> Idle : Đo lại hoàn tất (Success / PartialSuccess)
    Measuring --> Cancelled : Đổi Master giữa chừng (LeaderChanged)
    Adjusting --> Cancelled : Đổi Master giữa chừng (LeaderChanged)
    Verifying --> Cancelled : Đổi Master giữa chừng (LeaderChanged)
    Failed --> Idle : Reset trạng thái
    Cancelled --> Idle : Reset trạng thái
```

### Chi tiết 4 pha thực thi:

### Pha 1: `Measuring` (Đo lường)
- Master khởi tạo `RoundId = Guid.NewGuid().ToString("N")` và liên kết với `LeaderSessionId` hiện tại.
- Xóa bộ đệm mẫu cũ, gửi đồng loạt `TIME_REQUEST(t1)` đến tất cả các Worker đang kết nối (`ConnectedNodeIds`).
- Lắng nghe phản hồi `TIME_RESPONSE` qua sự kiện `MessageReceived`. Master ghi nhận thời điểm nhận $t_4$, tính $Offset$ và $RTT$, kiểm tra tính hợp lệ qua `ValidateSample`.
- Chờ đến khi nhận đủ mẫu từ các Worker hoặc chạm trần thời gian chờ (`SampleTimeoutMs`).

### Pha 2: `Adjusting` (Hiệu chỉnh)
- Master kiểm tra danh sách mẫu hợp lệ. Nếu không có mẫu nào, vòng kết thúc với kết quả `Failed`.
- Gọi `BerkeleyCalculator.ComputeAdjustments()` để tính mức hiệu chỉnh cho từng máy và cho chính Master.
- Master gửi `ADJUST(adjustmentMs)` tới từng Worker và đăng ký `TaskCompletionSource<AdjustmentResult>` để đợi phản hồi bất đồng bộ.
- Đồng thời, Master tự áp dụng Step cho chính mình thông qua `_clock.ApplyStep()`.

### Pha 3: `Verifying` (Đo lại & Xác minh)
- Sau khi tất cả các máy đã thực hiện xong Step (hoặc hết hạn chờ xác nhận), Master bước vào pha kiểm tra độ hội tụ (`RemeasurePhaseAsync`).
- Master gửi một lượt `TIME_REQUEST` mới để lấy lại các mốc thời gian sau hiệu chỉnh.
- Thu thập danh sách offset mới từ các Worker và **bắt buộc bổ sung mốc $0.0$ của Master**.
- Tính độ trải $\text{Spread} = \max - \min$.

### Pha 4: Hoàn tất & Tổng kết (`RoundSummary`)
- Đóng gói toàn bộ kết quả vào bản ghi bất biến `RoundSummary` gồm:
  - `Outcome`: `Success` (tất cả áp dụng thành công và có số đo lại), `PartialSuccess` (một số node thất bại), `Cancelled` (hủy bỏ), hoặc `Failed`.
  - `AcceptedSamples`, `RejectedSamples`, `AdjustmentResults`, `AverageOffsetMs`, `RemeasuredSpreadMs`.
- Bắn sự kiện `RoundCompleted` thông báo cho tầng UI và lưu trữ SQLite.
- Luôn bảo đảm đưa trạng thái về `Idle` trong khối `finally` để sẵn sàng cho các vòng đồng bộ kế tiếp.

---

## 3. Bộ Xử Lý Phía Worker (WorkerSyncHandler)

Tại các nút đóng vai trò Worker, `WorkerSyncHandler` chịu trách nhiệm tiếp nhận và xử lý bản tin từ Master:

### 3.1. Xử lý `TIME_REQUEST`
1. Đọc ngay lập tức thời điểm $t_2 = \text{ReadUtcMs()}$ để sai số lưu trữ là nhỏ nhất.
2. Kiểm tra tính hợp lệ của Master:
   - Node gửi phải khớp với `CurrentLeader.MasterNodeId`.
   - Phiên lãnh đạo `LeaderSessionId` trên bản tin phải khớp với phiên hiện tại (từ chối bản tin từ Master cũ rớt mạng).
3. Đọc thời điểm $t_3 = \text{ReadUtcMs()}$ ngay trước khi đóng gói `TIME_RESPONSE`.
4. Gửi `TIME_RESPONSE(t1, t2, t3)` ngược lại cho Master.

### 3.2. Xử lý `ADJUST` và Bảo Vệ Idempotency (Chống Lặp Lệnh)
Lệnh hiệu chỉnh làm thay đổi đồng hồ hệ thống. Nếu một lệnh bị mạng truyền lại 2 lần (retransmission) hoặc bị replay attack, đồng hồ sẽ bị nhảy sai lệch kép.

**Cơ chế bảo vệ 3 lớp của TV1:**
1. **Kiểm tra Session & RoundId:** Chỉ nhận lệnh khớp với `RoundId` và `LeaderSessionId` hiện hành.
2. **Hàng đợi chống lặp (Idempotency Cache):**
   - Sử dụng `HashSet<Guid> _processedMessageIds` kết hợp với `Queue<Guid> _processedQueue` (giới hạn 1000 ID gần nhất để tránh rò rỉ bộ nhớ).
   - Nếu `MessageId` đã tồn tại trong tập hợp $\implies$ Lập tức từ chối và gửi phản hồi `AdjustmentStatus.Rejected`, tuyệt đối **không gọi `ApplyStep()` lần thứ 2**.
3. **Áp dụng Step và gửi kết quả:** Gọi `_clock.ApplyStep()`, nhận kết quả thực thi và gửi phản hồi `ADJUST_RESULT` về Master.

---

## 4. Xử Lý Ngoại Lệ & Khả Năng Chống Chịu Sự Cố (Fault Tolerance)

| Tình huống sự cố | Cơ chế xử lý của Berkeley Engine |
|---|---|
| **Worker bị ngắt kết nối / sập nguồn** | Master thiết lập `CancellationTokenSource` với thời gian chờ riêng cho từng Worker. Nếu Worker không trả lời, mẫu được đánh dấu là `SampleStatus.RejectedTimeout`. Vòng vẫn tiếp tục với các Worker còn lại. |
| **Master bị phế truất giữa chừng** | `ILeadershipService.LeaderChanged` kích hoạt khi bầu chọn Bully hoàn tất. Orchestrator lập tức kích hoạt `_roundCts.Cancel()`, chuyển trạng thái sang `RoundState.Cancelled`, giải phóng các Task treo và hủy bỏ việc áp dụng Step dở dang. |
| **Không có Worker nào phản hồi** | Nếu không thu được bất kỳ mẫu hợp lệ nào, Orchestrator hủy bỏ pha Adjust và kết thúc vòng với `RoundOutcome.Failed`, không gây lỗi treo hệ thống. |
| **Đụng độ lệnh lặp / mạng chập chờn** | Cache Idempotency tại Worker đảm bảo mỗi lệnh chỉ được thực thi duy nhất 1 lần. |
