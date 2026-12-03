# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

Lời gọi:

`months_to_goal(1.000.000, 5.000.000, 800.000)`

Các tầng gọi đệ quy trong code cũ:

| Tầng | balance | Gọi tiếp | Giá trị hàm trả về |
|---|---:|---:|---|
| 1 | 1.000.000đ | 1.800.000đ | Không trả về được vì lỗi phát sinh ở tầng sâu hơn |
| 2 | 1.800.000đ | 2.600.000đ | Không trả về được vì lỗi phát sinh ở tầng sâu hơn |
| 3 | 2.600.000đ | 3.400.000đ | Không trả về được vì lỗi phát sinh ở tầng sâu hơn |
| 4 | 3.400.000đ | 4.200.000đ | Phát sinh `TypeError` khi tính `None + 1` |
| 5 | 4.200.000đ | 5.000.000đ | `None` vì thiếu `return` ở lời gọi đệ quy |
| 6 | 5.000.000đ | Không gọi tiếp | `0` vì điều kiện `balance == goal` đúng |

Tầng có `balance = 4.200.000đ` gọi tầng 6 và nhận về `0`. Phép tính `0 + 1` cho kết quả `1`, nhưng do không có `return`, tầng này không trả kết quả đó về mà tự động trả về `None`.

Khi tầng có `balance = 3.400.000đ` nhận `None` từ lời gọi tiếp theo, biểu thức `None + 1` gây lỗi `TypeError`. Lỗi tiếp tục truyền ra các tầng phía ngoài nên chúng cũng không trả về giá trị bình thường.

**Nguyên nhân:** Quên từ khóa `return` trước lời gọi đệ quy. Cần viết `return months_to_goal(...) + 1` nếu vẫn sử dụng cách đệ quy.

## 2. Điều kiện balance == goal và cơ sở đúng

Với `balance = 0`, `goal = 1.000.000`, `monthly = 300.000`, số dư qua từng tháng là:

- Ban đầu: 0đ
- Tháng 1: 300.000đ
- Tháng 2: 600.000đ
- Tháng 3: 900.000đ
- Tháng 4: 1.200.000đ

Điều kiện `balance == goal` không bao giờ đúng vì số dư tăng từ 900.000đ lên 1.200.000đ, không đi qua đúng 1.000.000đ. Đệ quy tiếp tục chạy và cuối cùng gây `RecursionError`.

Sửa điều kiện cơ sở thành `balance >= goal` để dừng khi số dư bằng hoặc vượt mục tiêu.

## 3. Góp 0đ: kiểm tra cần thêm

Nếu `monthly = 0`, số dư không thay đổi sau mỗi lần gọi. Nếu `balance < goal`, lời gọi đệ quy không tiến về điều kiện cơ sở. Với số tiền góp âm, số dư còn giảm xuống.

Cần kiểm tra `monthly <= 0` và trả về `None`. Đặt kiểm tra này trước vòng lặp hoặc trước lời gọi đệ quy, sau khi kiểm tra trường hợp đã đạt mục tiêu.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Số tháng cần góp:

`100.000.000 / 50.000 = 2.000 tháng`.

Nếu dùng đệ quy, hàm cần khoảng 2.001 tầng lời gọi (2.000 bước góp và một tầng cơ sở dừng). Con số này vượt giới hạn đệ quy mặc định của Python, thường khoảng 1.000 tầng, nên vẫn gây `RecursionError` dù đã sửa điều kiện cơ sở, kiểm tra tiền góp và `return`.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

Có thể dùng vòng lặp `while balance < goal`: mỗi vòng cộng `monthly` vào `balance` và tăng biến đếm `months` lên 1. Khi số dư đạt hoặc vượt mục tiêu thì trả về số tháng.

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n), mỗi tầng cần một khung lời gọi trên call stack |
| Vòng lặp | O(1), chỉ sử dụng một số biến đếm và số dư |

Vòng lặp phù hợp hơn vì xử lý được mục tiêu cần hàng chục nghìn tháng mà không làm tràn call stack.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Không nên tăng giới hạn đệ quy lên 100.000 để né lỗi vì:

- Không sửa được nguyên nhân thuật toán và vẫn có thể gặp lỗi khi số tầng tiếp tục tăng.
- Mỗi tầng đệ quy vẫn tiêu tốn bộ nhớ call stack.
- Đặt giới hạn quá cao có thể làm tràn stack của hệ thống, khiến chương trình hoặc tiến trình Python bị lỗi nghiêm trọng.

Nên đổi sang vòng lặp để dùng bộ nhớ phụ O(1).

## 7. Bốn bộ dữ liệu kiểm thử bổ sung

| Trường hợp | balance | goal | monthly | Kết quả mong đợi |
|---|---:|---:|---:|---:|
| Số dư vượt mục tiêu | 6.000.000 | 5.000.000 | 800.000 | `0` tháng |
| Góp vượt ở tháng cuối | 0 | 1.000.000 | 300.000 | `4` tháng |
| Góp 0đ | 1.000.000 | 5.000.000 | 0 | `None` |
| Mục tiêu cần 20.000 tháng | 0 | 20.000 | 1 | `20000` tháng |
