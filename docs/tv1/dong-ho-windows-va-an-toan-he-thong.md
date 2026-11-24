# Tương Tác Đồng Hồ Windows & An Toàn Hệ Thống

> **Tài liệu kỹ thuật:** Phục vụ nhóm báo cáo trình bày chi tiết về giao tiếp mức hệ điều hành, cơ chế bảo vệ an toàn và giải pháp kiểm thử đồng hồ.  
> **Module thực thi:** `src/Berkeley.Engine(tv1)/Clocks/`

---

## 1. Yêu Cầu Kỹ Thuật Khi Chỉnh Giờ Windows

Đồ án quy định **hiệu chỉnh đồng hồ Windows thật**, không sử dụng đồng hồ mô phỏng trong ứng dụng chạy thật.

### Thách thức kỹ thuật:
- Trên hệ điều hành Windows, thay đổi thời gian hệ thống là thao tác quản trị nhạy cảm, có nguy cơ ảnh hưởng đến chứng chỉ bảo mật (SSL/TLS), tác vụ lập lịch (Task Scheduler) và log hệ thống.
- Windows API yêu cầu tiến trình gọi phải sở hữu đặc quyền **`SeSystemtimePrivilege`** (thường chỉ có khi chạy ứng dụng dưới quyền **Administrator**).
- Thay đổi giờ cần phải thực hiện theo bước nhảy trực tiếp (**Step**), chấp nhận giờ có thể nhảy tiến hoặc nhảy lùi.

---

## 2. Hiện Thực WindowsClock & P/Invoke Win32 API

Trong [`WindowsClock.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Clocks/WindowsClock.cs), TV1 sử dụng kỹ thuật P/Invoke để gọi trực tiếp các API từ thư viện lõi `kernel32.dll` của Windows.

### 2.1. Cấu trúc `SYSTEMTIME`
Windows định nghĩa thời gian hệ thống qua cấu trúc 16-byte `SYSTEMTIME`:

```csharp
[StructLayout(LayoutKind.Sequential)]
internal struct SYSTEMTIME
{
    public ushort wYear;
    public ushort wMonth;
    public ushort wDayOfWeek;
    public ushort wDay;
    public ushort wHour;
    public ushort wMinute;
    public ushort wSecond;
    public ushort wMilliseconds;
}
```

### 2.2. Khai báo hàm Win32 API
```csharp
internal static class NativeMethods
{
    [DllImport("kernel32.dll", SetLastError = true)]
    public static extern bool SetSystemTime(ref SYSTEMTIME st);

    [DllImport("kernel32.dll")]
    public static extern void GetSystemTime(out SYSTEMTIME st);
}
```

> **Lưu ý quan trọng:** Hàm `SetSystemTime` nhận tham số là giờ chuẩn **UTC**. Việc dùng UTC giúp tránh hoàn toàn các lỗi liên quan đến múi giờ địa phương (Time Zone) và quy ước giờ mùa hè (Daylight Saving Time).

### 2.3. Quy trình thực hiện `ApplyStep` an toàn
Hàm `ApplyStep(string nodeId, string roundId, double adjustmentMs)` thực hiện theo quy trình 5 bước nghiêm ngặt:

1. **Ghi nhận mốc trước:** Đọc thời gian UTC hiện tại $T_{\text{before}} = \text{ReadUtcMs()}$.
2. **Tính toán thời điểm đích:** $T_{\text{target}} = T_{\text{before}} + \text{Round}(adjustmentMs)$.
3. **Chuyển đổi kiểu dữ liệu:** Chuyển $T_{\text{target}}$ thành cấu trúc `SYSTEMTIME`.
4. **Gọi hàm hệ thống:** Thực thi `NativeMethods.SetSystemTime(ref st)`.
5. **Xử lý mã lỗi Win32:**
   - Nếu thành công: Đọc lại $T_{\text{after}} = \text{ReadUtcMs()}$ và trả về `AdjustmentStatus.Applied`.
   - Nếu thất bại: Gọi `Marshal.GetLastWin32Error()`.
     - Nếu mã lỗi là `1314` (`ERROR_PRIVILEGE_NOT_HELD`) $\implies$ Trả về `AdjustmentStatus.PermissionDenied`.
     - Các mã lỗi khác $\implies$ Trả về `AdjustmentStatus.Failed`.
   - **Tuyệt đối không ném ngoại lệ (Exception)** làm sập ứng dụng; mọi trạng thái lỗi đều được gói gọn trong đối tượng `AdjustmentResult`.

---

## 3. Đọc Thời Gian Tuyệt Đối & Monotonic

Trong hệ phân tán, việc đo khoảng thời gian (duration/timeout) không được dựa vào đồng hồ thời gian thực (wall-clock) vì đồng hồ này có thể bị nhảy lùi khi đồng bộ.

TV1 tách bạch 2 nguồn thời gian trong `ISystemClock`:
- **`ReadUtcMs()`:** Dựa trên `DateTimeOffset.UtcNow.ToUnixTimeMilliseconds()`. Dùng để trao đổi mốc thời gian $t_1, t_2, t_3, t_4$ và áp dụng hiệu chỉnh.
- **`ReadMonotonicMs()`:** Dựa trên `System.Diagnostics.Stopwatch.GetTimestamp()`. Đồng hồ này đơn điệu tăng dần đều, không bao giờ nhảy ngược, độc lập với giờ hệ thống. Dùng cho:
  - Đo độ tuổi mẫu (`SampleAge`).
  - Đo thời gian chờ vòng (`Timeout`).
  - Ghi nhận trình tự audit log.

---

## 4. Thiết Kế `FakeClock` Phục Vụ Kiểm Thử Tự Động (Test Double)

Để kiểm thử toàn diện thuật toán mà không làm thay đổi giờ của máy tính lập trình viên hoặc server CI/CD, TV1 đã thiết kế [`FakeClock.cs`](file:///C:/berkeley-clock-synchronization/src/Berkeley.Engine(tv1)/Clocks/FakeClock.cs):

### Các tính năng đặc biệt của `FakeClock`:
1. **Thiết lập giờ tùy ý (`SetUtcMs`):** Cho phép test giả lập 2 máy lệch nhau 2 phút, 5 phút, hoặc lệch qua nửa đêm/khác ngày.
2. **Tiến thời gian đơn điệu (`AdvanceMonotonic`):** Giả lập thời gian trôi qua để test hết hạn timeout.
3. **Giả lập quyền (`SetPermission(false)`):** Kiểm tra xem hệ thống có xử lý đúng trạng thái `PermissionDenied` khi chạy không có quyền Admin hay không.
4. **Giả lập lỗi Win32 (`SimulateNextStepFail`):** Kiểm tra phản ứng của hệ thống khi API hệ điều hành từ chối thao tác.
5. **Lưu vết lịch sử (`ApplyHistory`):** Cho phép unit test kiểm tra chính xác số mili-giây đã được yêu cầu hiệu chỉnh.

> **Minh chứng an toàn:** 100% test trong `tests/Berkeley.Engine.Tests/` đều chạy thông qua `FakeClock`. Không có bất kỳ lệnh gọi `SetSystemTime` thật nào được kích hoạt trong môi trường kiểm thử tự động.
