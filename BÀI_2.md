# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Giảng viên Java giàu kinh nghiệm giảng dạy trực quan. Nhiệm vụ của bạn là giúp tôi tóm tắt và trực quan hóa tài liệu học tập về cơ chế hoạt động của Garbage Collection (GC) trong Java dưới đây.

Tài liệu đầu vào:
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."

Yêu cầu đầu ra cần tuân thủ nghiêm ngặt các ràng buộc sau:
1. Tóm tắt tài liệu trên thành một Bảng so sánh phân biệt rõ 2 vùng bộ nhớ chính: Young Generation và Old Generation theo đúng 4 tiêu chí sau:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
2. Cung cấp một sơ đồ ASCII đơn giản thể hiện quy trình/đường đi của một đối tượng từ khi được khởi tạo bằng từ khóa "new" cho đến khi được thăng cấp lên vùng Old Generation. Hãy chú thích ngắn gọn các bước chuyển tiếp.
3. Trình bày kết quả bằng tiếng Việt rõ ràng, dễ hiểu đối với học viên thực tập.
```

---

## 2. Phản hồi của AI sau khi chạy thử prompt tối ưu

### Bảng so sánh phân biệt các vùng bộ nhớ Heap trong Java

| Tiêu chí | Young Generation | Old Generation (Tenured) |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Eden Space, Survivor Space 0 (S0), Survivor Space 1 (S1) | Không chia vùng con cụ thể (lưu trữ trực tiếp đối tượng thăng cấp) |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo ra (thường có vòng đời ngắn) | Các đối tượng có thời gian sống lâu dài, đã vượt qua ngưỡng tuổi của Young Gen |
| **Điều kiện kích hoạt GC** | Eden Space bị đầy bộ nhớ | Old Generation bị đầy bộ nhớ |
| **Tốc độ thực thi của GC** | **Minor GC**: Rất nhanh vì kích thước vùng nhỏ và hầu hết đối tượng đã chết | **Major GC / Full GC**: Rất chậm vì phải duyệt toàn bộ Heap và kích hoạt cơ chế Stop-the-world (dừng ứng dụng) |

### Sơ đồ ASCII trực quan hóa vòng đời đối tượng

```text
[Từ khóa: new]
       │
       ▼
┌──────────────┐
│  Eden Space  │ ──(Minor GC kích hoạt khi Eden đầy)──> [Đối tượng chết tiêu hủy]
└──────────────┘
       │ (Sống sót)
       ▼
┌──────────────┐
│Survivor (S0) │ <─── Sau mỗi đợt Minor GC, đối tượng di chuyển luân phiên ───┐
└──────────────┘                                                               │
       │ (Sống sót)                                                            │
       ▼                                                                       │
┌──────────────┐                                                               │
│Survivor (S1) │ ──────────────────────────────────────────────────────────────┘
└──────────────┘
       │
       │ (Đạt ngưỡng tuổi thọ nhất định - MaxTenuringThreshold)
       ▼ [Thăng cấp / Promoted]
┌──────────────────┐
│  Old Generation  │ ──(Vùng này đầy -> Kích hoạt Major/Full GC)──> [Dọn dẹp & giải phóng]
└──────────────────┘
```
