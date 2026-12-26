# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| `1. Quét vé` | `code_text` (`str`) | Chuẩn hóa `strip().upper()`, thêm mã vé vào `scanned` (`set`); in `Mời vào, ghế <ghế>.` | Vé không có trong `tickets` (hoặc đã hoàn) → `Lỗi: Vé không thuộc suất chiếu này: <MÃ>`; vé đã có trong `scanned` → `Lỗi: Vé <MÃ> đã quét, ghế <ghế>` |
| `2. Hoàn vé` | `code_text` (`str`) | Xóa vé khỏi `tickets` bằng `tickets.pop(code)`; in `Đã hoàn vé, ghế <ghế> được mở bán lại.` | Vé không thuộc suất chiếu → `Lỗi: Vé không thuộc suất chiếu này: <MÃ>`; vé đã nằm trong `scanned` → `Lỗi: Vé đã quét, không hoàn được` |
| `3.1. Số khách đã vào` | Chọn `1` trong menu phụ | In `Đã vào <k>/<n> khách` (`k = len(scanned)`, `n = len(tickets)`) | Suất chiếu sau khi hoàn vé tự cập nhật mẫu số `n` |
| `3.2. Danh sách vé chưa vào` | Chọn `2` trong menu phụ | In `Chưa vào: <mã1> (<ghế1>), ...` theo đúng thứ tự bán (thứ tự chèn trong `tickets`) | Tất cả đã vào → `Tất cả khách đã vào phòng chiếu.` |
| `4. Thoát` / chọn sai | `choice` (`str`) | Nhập `4` → `Đã vào <k>/<n> khách. Đóng cửa phòng chiếu!` rồi thoát | Menu phụ khác `1-2` → `Lựa chọn không hợp lệ.`; menu chính khác `1-4` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `tickets = make_show()` (`dict` gồm 8 vé mẫu `LT1001`–`LT1008` ánh xạ `mã vé -> ghế` theo đúng thứ tự bán) và `scanned = set()` rỗng.
2. Vòng lặp `while True`: gọi `show_menu()` và đọc `choice`.
3. Trong khối `try ... except ValueError as err`:
   - Nhánh `1`: đọc `code_text`, gọi `scan(tickets, scanned, code_text)` tra cứu trực tiếp bằng `dict`/`set` trong $O(1)$, không duyệt danh sách vé.
   - Nhánh `2`: đọc `code_text`, gọi `refund(tickets, scanned, code_text)` kiểm tra vé tồn tại và chưa quét rồi `pop(code)` khỏi `tickets`.
   - Nhánh `3`: menu phụ xem `arrived_line` hoặc liệt kê `not_arrived`.
   - Nhánh `4`: in thống kê lần cuối và thoát.
4. Mọi ngoại lệ `ValueError` được bắt ở `main()` và in chuẩn `Lỗi: <thông báo>`.

## 3. Sau từng thao tác

Bắt đầu từ `make_show()` (`8` vé `LT1001`–`LT1008`), `scanned = set()`:

| Thao tác | `scanned` | Số vé của suất | Kết quả |
| --- | --- | --- | --- |
| `scan("LT1001")` | `{"LT1001"}` | `8` | `Mời vào, ghế F07.` |
| `scan("lt1001")` | `{"LT1001"}` | `8` | `Lỗi: Vé LT1001 đã quét, ghế F07` |
| `scan("LT2001")` | `{"LT1001"}` | `8` | `Lỗi: Vé không thuộc suất chiếu này: LT2001` |
| `scan("lt1003")` | `{"LT1001", "LT1003"}` | `8` | `Mời vào, ghế G01.` |
| `refund("LT1005")` | `{"LT1001", "LT1003"}` | `7` | `Đã hoàn vé, ghế H10 được mở bán lại.` |
| `refund("LT1003")` | `{"LT1001", "LT1003"}` | `7` | `Lỗi: Vé đã quét, không hoàn được` |
| `arrived_line` | `{"LT1001", "LT1003"}` | `7` | `Đã vào 2/7 khách` |
| `not_arrived` | `{"LT1001", "LT1003"}` | `7` | `LT1002 (F08), LT1004 (G02), LT1006 (H11), LT1007 (A01), LT1008 (A02)` |
| `scan("LT1005")` | `{"LT1001", "LT1003"}` | `7` | `Lỗi: Vé không thuộc suất chiếu này: LT1005` |

## 4. Dict, set và Big-O

- `tickets` là **`dict`** (`mã vé -> ghế`): trong Python 3.7+, `dict` vừa hỗ trợ tra cứu/xóa khóa trung bình $O(1)$, vừa **giữ nguyên thứ tự bán** (thứ tự chèn) nên `not_arrived` liệt kê đúng thứ tự bán mà không cần sắp xếp lại.
- `scanned` là **`set`** (chứa các mã vé đã quét): đảm bảo mỗi mã vé duy nhất, kiểm tra vé quét lặp và thêm vé đã quét đều đạt $O(1)$ trung bình.

| Hàm | Thời gian | Bộ nhớ phụ | Ghi chú |
| --- | --- | --- | --- |
| `scan` | $O(1)$ trung bình | $O(1)$ | `code not in tickets`, `code in scanned`, `scanned.add(code)` đều dùng bảng băm |
| `refund` | $O(1)$ trung bình | $O(1)$ | Kiểm tra khóa và `tickets.pop(code)` đều $O(1)$ |
| `arrived_line` | $O(1)$ | $O(1)$ | Chỉ đọc `len(scanned)` và `len(tickets)` |
| `not_arrived` | $O(n)$ | $O(n)$ | Duyệt 1 lượt `tickets.items()` ($n$ vé), kiểm tra `code not in scanned` tốn $O(1)$ mỗi vé |
