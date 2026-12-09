# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không nhập | Từng dòng `<i>. <tiền>đ` và dòng `Điểm: <p> - Hạng: <hạng>` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 2 | Số tiền hóa đơn (`str` ép sang `int`) | `Đã thêm hóa đơn <tiền>đ. Điểm mới: <p>.` | Số tiền sai (`< 1000`, `> 5000000`, số thực, chữ, rỗng): `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`, lịch sử giữ nguyên |
| 3 | Ngưỡng (`str` ép sang `int` dương) | `Có <k> hóa đơn từ <ngưỡng>đ trở lên.` | Ngưỡng không phải số nguyên dương: `Lỗi: Ngưỡng phải là số nguyên dương` |
| 4 | Không nhập | `Hóa đơn lớn nhất: <tiền>đ` | Lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 5 | Lựa chọn (`str` = `"5"`) | `Cảm ơn quý khách. Hẹn gặp lại!` và dừng | Menu sai (`0`, `6`, `abc`, rỗng...): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình
1. Khởi tạo `bills = make_bills()` trong `main()`.
2. Lặp vô hạn:
   - Gọi `show_menu()`.
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - `choice == "1"`: gọi `show_history(bills)`.
   - `choice == "2"`: hỏi số tiền hóa đơn, gọi `add_bill(bills, amount_text)` trong `try...except ValueError`, in kết quả hoặc `Lỗi: <thông báo>`.
   - `choice == "3"`: gọi `count_menu(bills)`.
   - `choice == "4"`: nếu `not bills` in `Chưa có hóa đơn nào.`; ngược lại tính `largest(bills)` và in `Hóa đơn lớn nhất: <tiền>đ`.
   - `choice == "5"`: in `Cảm ơn quý khách. Hẹn gặp lại!` và `break`.
   - Trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points` | `not bills` (list rỗng) -> trả về `0` | `(bills[0] // 10000) + total_points(bills[1:])` | `bills[1:]` giảm dần độ dài 1 phần tử sau mỗi lời gọi nên luôn chạm list rỗng `[]` |
| `count_big` | `not bills` (list rỗng) -> trả về `0` | `(1 if bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi cắt bỏ phần tử đầu `bills[0]`, số phần tử còn lại giảm đều về `0` |
| `largest` | `not bills` -> `None`; `len(bills) == 1` -> `bills[0]` | So sánh `bills[0]` với `rest_max = largest(bills[1:])`, trả về số lớn hơn | Độ dài lát cắt `bills[1:]` giảm dần cho tới khi còn 1 phần tử hoặc rỗng |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:
- `total_points([45000, 120000, 59000])`
- `(45000 // 10000) + total_points([120000, 59000])` = `4 + ...`
- `4 + ((120000 // 10000) + total_points([59000]))` = `4 + (12 + ...)`
- `4 + (12 + ((59000 // 10000) + total_points([])))` = `4 + (12 + (5 + 0))` = `21`.

## 4. Hội viên có 5.000 hóa đơn
- Khi `bills` có `5.000` phần tử, mỗi lần gọi đệ quy tạo thêm một khung ngăn xếp (stack frame) và lát cắt `bills[1:]`, đẩy độ sâu đệ quy lên `5.001` tầng.
- Giới hạn độ sâu đệ quy mặc định của Python thường là `1.000` tầng, nên sẽ gặp `RecursionError: maximum recursion depth exceeded` (và tốn thêm thời gian/bộ nhớ do `bills[1:]` sao chép lát cắt qua từng tầng).