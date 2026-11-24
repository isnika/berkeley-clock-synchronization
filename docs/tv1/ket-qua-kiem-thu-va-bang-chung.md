# Báo Cáo Kết Quả Kiểm Thử & Minh Chứng TV1

> **Tài liệu kiểm chứng:** Cung cấp danh sách kết quả test, bằng chứng thực thi lệnh và hướng dẫn chạy kiểm thử phục vụ báo cáo nghiệm thu.  
> **Project kiểm thử:** `tests/Berkeley.Engine.Tests/Berkeley.Engine.Tests.csproj`

---

## 1. Kết Quả Kiểm Thử Tổng Thể

Toàn bộ logic nghiệp vụ, tính toán toán học, cơ chế đồng hồ và máy trạng thái của TV1 được kiểm chứng thông qua **31 bài kiểm thử tự động** (Unit Tests & Integration Tests) sử dụng framework MSTest của Microsoft:

```text
================================================================================
Test Run Successful.
Total tests: 31
     Passed: 31
     Failed:  0
    Skipped:  0
 Total time: 1.5247 Seconds
Build succeeded: 0 Warning(s), 0 Error(s)
================================================================================
```

---

## 2. Bảng Ma Trận Chi Tiết 31 Ca Kiểm Thử

### Nhóm 1: Tính toán Offset và RTT (`OffsetCalculationTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 1 | `ComputeOffset_WorkerFasterThanMaster_ReturnsPositiveOffset` | Worker nhanh hơn Master 100ms $\implies$ offset dương ($+50\text{ ms}$), RTT đúng | **PASSED** |
| 2 | `ComputeOffset_WorkerSlowerThanMaster_ReturnsNegativeOffset` | Worker chậm hơn Master $\implies$ offset âm ($-150\text{ ms}$) | **PASSED** |
| 3 | `ComputeOffset_PerfectSync_ReturnsZeroOffset` | Hai đồng hồ trùng khớp hoàn toàn $\implies$ offset bằng $0.0\text{ ms}$ | **PASSED** |

### Nhóm 2: Tính trung bình Berkeley & Mức chỉnh (`AveragingTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 4 | `ComputeAdjustments_SixNodes_AverageCorrect` | Kịch bản 6 máy trong tài liệu: d_avg = -5 phút, tính đúng mức chỉnh cho từng node | **PASSED** |
| 5 | `ComputeAdjustments_NoValidSamples_ReturnsNull` | Không có mẫu hợp lệ nào $\implies$ trả về `null` an toàn | **PASSED** |
| 6 | `ComputeAdjustments_MasterAlsoAdjusts` | Master bắt buộc phải tự hiệu chỉnh chính mình ($a_M = d_{\text{avg}}$) | **PASSED** |

### Nhóm 3: Kiểm thử đồng hồ & Quyền Windows (`ClockTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 7 | `FakeClock_ApplyStep_UpdatesTime` | Áp dụng Step cộng đúng lượng mili-giây vào đồng hồ | **PASSED** |
| 8 | `FakeClock_NoPermission_ReturnsPermissionDenied` | Giả lập thiếu quyền Admin $\implies$ trả về `PermissionDenied`, giờ không đổi | **PASSED** |
| 9 | `FakeClock_NegativeAdjustment_ClocksGoBack` | Hiệu chỉnh âm $\implies$ đồng hồ nhảy lùi thời gian chính xác | **PASSED** |
| 10 | `FakeClock_SimulatedApiFail_ReturnsFailed` | Giả lập lỗi API Win32 $\implies$ trả về `Failed`, không gây crash hệ thống | **PASSED** |

### Nhóm 4: Đóng gói và Giải mã JSON (`MessageEnvelopeTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 11 | `MessageEnvelope_JsonRoundtrip_PreservesTimeResponsePayload` | Đóng gói và giải mã MessageEnvelope qua System.Text.Json bảo toàn dữ liệu | **PASSED** |

### Nhóm 5: Kiểm tra mẫu hợp lệ & Độ trải (`ValidateSampleTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 12 | `ValidateSample_ValidSample_ReturnsTrue` | Mẫu đo chuẩn trong giới hạn $\implies$ chấp nhận hợp lệ | **PASSED** |
| 13 | `ValidateSample_WrongRoundId_ReturnsFalse` | Mẫu thuộc vòng cũ (sai RoundId) $\implies$ từ chối | **PASSED** |
| 14 | `ValidateSample_SampleTooOld_ReturnsFalse` | Tuổi mẫu vượt quá `SampleMaxAgeMs` $\implies$ từ chối | **PASSED** |
| 15 | `ValidateSample_NegativeRtt_ReturnsFalse` | Mẫu có RTT âm $\implies$ từ chối | **PASSED** |
| 16 | `ValidateSample_RttTooHigh_ReturnsFalse` | Mẫu có RTT vượt ngưỡng nghẽn mạng `MaxRttMs` $\implies$ từ chối | **PASSED** |
| 17 | `ComputeSpread_MultipleOffsets_CalculatesCorrectSpread` | Tính đúng độ trải cực đại $\text{Spread} = \max - \min$ | **PASSED** |

### Nhóm 6: Vòng đời Node Application (`NodeApplicationTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 18 | `GetSnapshot_BeforeStart_ReturnsStandalone` | Snapshot trước khi chạy có vai trò `Standalone` | **PASSED** |
| 19 | `StartAsync_UpdatesRoleAndFiresSnapshotChanged` | StartAsync cập nhật vai trò theo Leader và bắn sự kiện `SnapshotChanged` | **PASSED** |
| 20 | `TriggerSyncNowAsync_NotMaster_ReturnsFalse` | Nút không phải Master bấm Đồng bộ ngay $\implies$ trả về `false` | **PASSED** |
| 21 | `StopAsync_StopsNodeAndResetsRole` | Dừng Node đưa trạng thái về `Standalone` và giải phóng tài nguyên | **PASSED** |

### Nhóm 7: Điều phối vòng Master (`SyncRoundOrchestratorTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 22 | `RunRoundAsync_NotMaster_ReturnsNull` | Gọi vòng khi không có quyền Master $\implies$ từ chối chạy | **PASSED** |
| 23 | `RunRoundAsync_LeaderChangedMidRound_ReturnsCancelled` | Master bị thay thế giữa chừng $\implies$ hủy vòng ngay, trả về `Cancelled` | **PASSED** |
| 24 | `RunRoundAsync_WithWorker_CompletesSuccessfully` | Vòng đồng bộ tích hợp hoàn chỉnh 2 máy $\implies$ kết thúc `Success`, 2 kết quả Step | **PASSED** |
| 25 | `RunRoundAsync_WorkerTimeout_RecordsTimeoutSample` | Worker không phản hồi $\implies$ ghi nhận timeout và kết thúc vòng | **PASSED** |

### Nhóm 8: Xử lý phía Worker (`WorkerSyncHandlerTests`)
| STT | Tên ca kiểm thử | Mô tả mục tiêu kiểm tra | Kết quả |
|:---:|---|---|:---:|
| 26 | `HandleTimeRequest_Valid_SendsTimeResponse` | Nhận `TIME_REQUEST` $\implies$ phản hồi `TIME_RESPONSE` đủ $t_2, t_3$ | **PASSED** |
| 27 | `HandleTimeRequest_FromNonMaster_Ignored` | `TIME_REQUEST` không phải từ Master hiện hành $\implies$ bỏ qua | **PASSED** |
| 28 | `HandleTimeRequest_StaleLeaderSession_Ignored` | `TIME_REQUEST` từ phiên Master cũ $\implies$ bỏ qua | **PASSED** |
| 29 | `HandleAdjust_Valid_AppliesStepAndSendsResult` | Nhận `ADJUST` hợp lệ $\implies$ áp dụng Step và gửi `ADJUST_RESULT` (Applied) | **PASSED** |
| 30 | `HandleAdjust_DuplicateMessageId_Idempotent` | Nhận lại cùng `MessageId` lần 2 $\implies$ từ chối (Rejected), không cộng giờ 2 lần | **PASSED** |
| 31 | `HandleAdjust_ExpiredByUTC_StillApplied_BecauseSessionValidationSuffices` | Lệnh gửi từ máy khác có mốc UTC cũ vẫn được áp dụng vì đã có session validation | **PASSED** |

---

## 3. Lệnh Tái Hiện & Kiểm Tra Độc Lập

Để chạy và thẩm định lại toàn bộ các bài kiểm thử của TV1 từ dòng lệnh:

```powershell
# Chạy toàn bộ test của module Engine
dotnet test "tests/Berkeley.Engine.Tests/Berkeley.Engine.Tests.csproj" --verbosity normal

# Build toàn bộ solution ở chế độ Release
dotnet build "BerkeleyTimeSync.sln" --configuration Release
```
