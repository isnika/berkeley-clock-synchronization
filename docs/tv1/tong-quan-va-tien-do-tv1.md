# Báo Cáo Tổng Quan & Tiến Độ TV1 — Berkeley Engine & Contracts

> **Người thực hiện:** Thành viên 1 (TV1)  
> **Module phụ trách:** `src/Berkeley.Contracts(chung)/` và `src/Berkeley.Engine(tv1)/`  
> **Mục đích tài liệu:** Tổng hợp toàn bộ công việc, kiến trúc, hợp đồng dữ liệu và tiến độ để các thành viên khác (đặc biệt nhóm làm báo cáo) nắm bắt và đưa vào báo cáo đồ án môn Các Hệ Thống Phân Tán.

---

## 1. Vai Trò & Trách Nhiệm Của TV1

Trong kiến trúc phân tầng 3 module của đồ án, **TV1 là hạt nhân tính toán và điều phối logic đồng bộ**:

```
┌────────────────────────────────────────────────────────┐
│               Berkeley.Desktop (TV3)                   │
│        (WPF / Avalonia GUI, SQLite, Audit Log)         │
└───────────────────────────▲────────────────────────────┘
                            │ gọi INodeApplication
┌───────────────────────────┴────────────────────────────┐
│                Berkeley.Engine (TV1)                   │  ◄── PHẠM VI TV1
│  (Thuật toán Berkeley, WindowsClock, Điều phối vòng)  │
└───────────────────────────▲────────────────────────────┘
                            │ dùng INetworkTransport, ILeadershipService
┌───────────────────────────┴────────────────────────────┐
│              Berkeley.Networking (TV2)                 │
│         (TCP Socket, Bully Election, Heartbeat)        │
└────────────────────────────────────────────────────────┘
```

### Trách nhiệm chính của TV1:
1. **Thiết kế hợp đồng dữ liệu dùng chung (`Berkeley.Contracts`)**: Định nghĩa toàn bộ MessageEnvelope, DTO, Enums, Interfaces (`ISystemClock`, `INodeApplication`, `INetworkTransport`, `ILeadershipService`, `IAuditSink`) cho cả 3 thành viên làm việc ăn khớp.
2. **Hiện thực lõi thuật toán Berkeley (`BerkeleyCalculator`)**: Đo thời gian 4 mốc ($t_1, t_2, t_3, t_4$), tính offset, tính RTT, loại trừ mẫu lỗi, tính trung bình toàn cụm (bao gồm Master), tính mức hiệu chỉnh từng máy và độ trải (spread) sau đồng bộ.
3. **Tương tác đồng hồ hệ thống Windows (`WindowsClock` / `FakeClock`)**: Gọi P/Invoke Win32 API `SetSystemTime`, kiểm tra đặc quyền `SeSystemtimePrivilege`, bọc an toàn và cung cấp `FakeClock` phục vụ kiểm thử tự động.
4. **Bộ điều phối vòng phía Master (`SyncRoundOrchestrator`)**: State machine quản lý vòng đời đồng bộ 4 pha (`Measuring` $\to$ `Adjusting` $\to$ `Verifying` $\to$ `Idle`), xử lý timeout, Worker rớt mạng, Master bị thay thế giữa chừng.
5. **Bộ xử lý phía Worker (`WorkerSyncHandler`)**: Tiếp nhận `TIME_REQUEST`, đóng dấu thời gian $t_2, t_3$, nhận `ADJUST`, xác thực phiên Master, áp dụng Step và đảm bảo tính bất biến (Idempotency chống lặp lệnh).
6. **Facade điều khiển toàn diện (`NodeApplication`)**: Hiện thực interface `INodeApplication`, quản lý vòng đời Node (Start/Stop), phát sự kiện `SnapshotChanged` và `RoundCompleted` cho GUI hiển thị.

---

## 2. Đối Chiếu Danh Mục Đầu Việc (A1 – A10)

| Mã | Đầu việc được giao | Trạng thái | Minh chứng trong mã nguồn |
|---|---|:---:|---|
| **A1** | Mô hình mẫu đo, timestamp UTC/monotonic, format bản tin JSON | **Hoàn thành** | [`Models.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Contracts(chung)/Models.cs): `MessageEnvelope`, `TimeRequestPayload`, `ClockSample`, `AdjustPayload` |
| **A2** | Ước lượng offset từ 4 mốc $t_1-t_4$, kiểm tra mẫu hợp lệ | **Hoàn thành** | [`BerkeleyCalculator.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Synchronization/BerkeleyCalculator.cs): `ComputeOffset()`, `ValidateSample()` |
| **A3** | Tính trung bình cụm có Master, tính mức chỉnh từng Node | **Hoàn thành** | [`BerkeleyCalculator.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Synchronization/BerkeleyCalculator.cs): `ComputeAdjustments()`, Master tự chỉnh $a_M = d_{\text{avg}}$ |
| **A4** | Đọc giờ, Step và đồng hồ giả lập (`ISystemClock`, `FakeClock`) | **Hoàn thành** | [`WindowsClock.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Clocks/WindowsClock.cs), [`FakeClock.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Clocks/FakeClock.cs) |
| **A5** | Quyền hệ thống, Win32 Error, đọc lại giờ sau Step | **Hoàn thành** | `WindowsClock.ApplyStep()` xử lý mã lỗi Win32 1314 (`ERROR_PRIVILEGE_NOT_HELD`), trả về `AdjustmentResult` |
| **A6** | Thu mẫu $\to$ Tính toán $\to$ Gửi chỉnh $\to$ Chờ kết quả $\to$ Đo lại | **Hoàn thành** | [`SyncRoundOrchestrator.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Runtime/SyncRoundOrchestrator.cs): State machine 4 pha hoàn chỉnh |
| **A7** | Kiểm tra Master, phiên, vòng, tuổi mẫu, chống lặp lệnh | **Hoàn thành** | [`WorkerSyncHandler.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Runtime/WorkerSyncHandler.cs): Cache 1000 MessageId, kiểm tra LeaderSessionId |
| **A8** | Timeout, mất Worker, đổi Master giữa vòng | **Hoàn thành** | `SyncRoundOrchestrator.cs`: `CancellationTokenSource`, `OnLeaderChanged`, hủy vòng và chuyển sang `Cancelled` |
| **A9** | API điều khiển Node (`INodeApplication`) cho GUI | **Hoàn thành** | [`NodeApplication.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Runtime/NodeApplication.cs): `StartAsync()`, `StopAsync()`, `TriggerSyncNowAsync()`, `GetSnapshot()` |
| **A10** | Bộ kiểm thử tự động toàn diện (Unit & Integration) | **Hoàn thành** | [`tests/Berkeley.Engine.Tests/`](file:///C:/berkeley-clock-synchronization/tests/Berkeley.Engine.Tests/): **31/31 test PASSED 100%** |

---

## 3. Ranh Giới Module & Hợp Đồng Giao Tiếp

TV1 tuân thủ nghiêm ngặt nguyên tắc đóng gói hướng module:
- **Không đụng mã mạng Socket TCP của TV2**: TV1 chỉ giao tiếp thông qua interface `INetworkTransport` (hàm `SendAsync`, sự kiện `MessageReceived`) và `ILeadershipService` (hàm `CurrentLeader`, sự kiện `LeaderChanged`).
- **Không phụ thuộc WPF/Avalonia của TV3**: TV1 chỉ cung cấp giao diện `INodeApplication` kèm `NodeSnapshot` dạng immutable record và sự kiện `SnapshotChanged`. TV1 ghi audit log qua `IAuditSink`.
- **An toàn tuyệt đối cho hệ thống**: `SetSystemTime` chỉ được gọi duy nhất tại `ISystemClock.ApplyStep()`. Trong suốt quá trình chạy test tự động, 100% test sử dụng `FakeClock`, tuyệt đối không làm sai lệch đồng hồ của máy phát triển hay CI runner.

---

## 4. Tài Liệu Chi Tiết Đi Kèm

Nhóm báo cáo có thể trích xuất trực tiếp số liệu, sơ đồ và công thức từ các tài liệu thành phần trong thư mục này:
1. [Thuật Toán & Công Thức Berkeley](thuat-toan-va-cong-thuc-berkeley.md): Giải thích 4 mốc thời gian, công thức toán học, ví dụ 6 máy số liệu mẫu.
2. [Kiến Trúc & State Machine Engine](kien-truc-va-state-machine-engine.md): Sơ đồ chuyển pha, cơ chế xử lý Worker, timeout và chống trùng lệnh.
3. [Đồng Hồ Windows & An Toàn Hệ Thống](dong-ho-windows-va-an-toan-he-thong.md): Cơ chế P/Invoke Win32 API, phân tích quyền Admin và thiết kế `FakeClock`.
4. [Phân Tích & Sửa Lỗi Logic Mạng Thật](phan-tich-va-sua-loi-logic.md): Phân tích chi tiết 2 bug quan trọng (kiểm tra tuổi lệnh cross-machine và đo spread thiếu Master) giúp hệ thống chạy thông suốt trên mạng thật.
5. [Kết Quả Kiểm Thử & Bằng Chứng](ket-qua-kiem-thu-va-bang-chung.md): Bảng tổng hợp kết quả 31/31 unit tests và test tích hợp.
