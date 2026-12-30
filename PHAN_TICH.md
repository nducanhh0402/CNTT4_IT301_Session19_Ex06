# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
| 1 | ['05:30', '09:15', '22:00'] và ['06:00', '13:00'] | ['05:30', '06:00', '09:15', '13:00', '22:00'] |

Bến cuối cùng (An Sương, ở chỉ số 2) không bao giờ được trộn vì vòng lặp dùng range(1, len(schedules) - 1), với 3 bến là range(1, 2) nên chỉ chạy k = 1 rồi dừng.

## 2. Các giá trị k theo số bến

Với range(1, len(schedules) - 1):
- 1 bến: range(1, 0) -> không có k nào (rỗng).
- 2 bến: range(1, 1) -> không có k nào (rỗng).
- 3 bến: range(1, 2) -> k = 1.
- 4 bến: range(1, 3) -> k = 1, 2.

## 3. Lỗi làm đổi lịch gốc

Dòng result = schedules[0] chỉ gán tham chiếu chứ không tạo list mới, nên result và schedules[0] cùng trỏ tới một list. Khi chỉ có 1 bến, vòng lặp không chạy nên hàm trả về đúng list gốc đó; lúc bảng điện tử gọi append('21:00') thì lịch gốc của bến cũng bị thêm theo. Còn khi có từ 2 bến trở lên và hàm merge được gọi, merge luôn tạo ra một list mới rồi gán lại vào result nên result không còn trỏ tới schedules[0] nữa.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng gây IndexError vào ngày nghỉ lễ là result = schedules[0], vì khi schedules rỗng [] thì không có phần tử ở chỉ số 0.

Cách sửa để cả ba lỗi cùng hết là khởi tạo result = [] rồi duyệt hết mọi bến bằng for schedule in schedules: result = merge(result, schedule). Khi đó:
- Danh sách rỗng [] thì vòng lặp không chạy, trả thẳng [] không bị lỗi chỉ số.
- Mọi bến kể cả bến cuối cùng đều được trộn.
- Chỉ có 1 bến thì vẫn gọi merge([], only) tạo ra một list mới hoàn toàn, thêm 21:00 bên ngoài không ảnh hưởng list gốc.

## 5. Các lần gọi merge sau khi sửa

Với ba bến [mien_dong, mien_tay, an_suong]:
- Lần 1: trộn [] với ['05:30', '09:15', '22:00'] -> 0 phép so sánh, kết quả ['05:30', '09:15', '22:00'].
- Lần 2: trộn ['05:30', '09:15', '22:00'] với ['06:00', '13:00'] -> 4 phép so sánh, kết quả ['05:30', '06:00', '09:15', '13:00', '22:00'].
- Lần 3: trộn ['05:30', '06:00', '09:15', '13:00', '22:00'] với ['07:00', '10:30', '23:00'] -> 7 phép so sánh, kết quả ['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00'].

Tổng cộng: 11 phép so sánh.

## 6. Số phép so sánh của trộn lần lượt

Trộn hai list độ dài a và b tốn tối đa a + b - 1 phép so sánh (nếu một list rỗng thì 0 phép). Với k bến, mỗi bến m chuyến, bắt đầu từ list rỗng:
- Lần 1: 0 phép.
- Lần 2 đến k: (2m - 1) + (3m - 1) + ... + (km - 1) = m * (k - 1) * (k + 2) / 2 - (k - 1), bậc O(k^2 * m).

Thay số:
- k = 3, m = 50: 99 + 149 = 248 phép so sánh.
- k = 30, m = 50: 50 * 29 * 32 / 2 - 29 = 23171 phép so sánh.

## 7. So với nối rồi Merge sort

Nối tất cả k list mất O(k * m). Gọi Merge sort trên N = k * m phần tử tốn O(N log N) = O(k * m * log(k * m)).

Cách nối rồi Merge sort tốt hơn trộn lần lượt khi số bến k lớn (khi k lớn hơn log2(k * m)). Ví dụ với k = 30, m = 50 thì 1500 * log2(1500) khoảng 16500, nhỏ hơn 23171 phép của trộn lần lượt. Ngược lại, khi ít bến như k = 2 hoặc 3 thì trộn lần lượt nhanh hơn vì tận dụng được việc từng bến đã xếp sẵn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Không bến: [] | [] | [] |
| Một bến: [['08:00', '20:00']] (sau đó board.append('21:00')) | board = ['08:00', '20:00', '21:00'], gốc = ['08:00', '20:00'] | board = ['08:00', '20:00', '21:00'], gốc = ['08:00', '20:00'] |
| Hai bến: [['06:00', '14:00'], ['05:00', '12:00']] | ['05:00', '06:00', '12:00', '14:00'] | ['05:00', '06:00', '12:00', '14:00'] |
| Có bến rỗng ở giữa: [['05:30', '10:00'], [], ['07:00', '12:00']] | ['05:30', '07:00', '10:00', '12:00'] | ['05:30', '07:00', '10:00', '12:00'] |
