# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

`amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`:

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---:|---:|---|---:|---|
| 0 | `900` | `[900]` | `-200` | Không |
| 1 | `350` | `[900, 350]` | `350` | **Có** (chính `amounts[1]`) → trả `((1, 1), 2)` |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi**: `seen.append(amounts[j])` đặt **trước** `if need in seen:` (dòng 8 trước dòng 10).
- **Trái với bước**: **B4 và B5** (phải tra `need` trong `seen` **trước**, rồi mới ghi khoản đang xét vào `seen`).
- **Vì sao khoản 1500 và 1600 không lộ lỗi**:
  - `1500`: không có phần tử nào bằng $1500 / 2 = 750$ trong mảng nên không tự ghép với chính nó.
  - `1600`: không có phần tử nào bằng $1600 / 2 = 800$ đứng trước cặp `(350, 1250)` (chỉ số 1 và 2).

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với sổ `n = 60.000` đơn không có cặp khớp, `seen` là `list` nên mỗi lần kiểm tra `need in seen` ở bước `j` phải duyệt tuyến tính từ đầu đến `j` (tốn `j + 1` phép so sánh).
- Tổng số phép so sánh: $1 + 2 + \dots + 60000 = \frac{60000 \times 60001}{2} \approx 1{,}8 \times 10^9$ phép so sánh! Vì thao tác bên trong vòng lặp tốn $O(n)$ nên cả hàm là $O(n^2)$ dù chỉ có một vòng `for`.

## 4. Ghi gì vào từ điển

Cần lưu `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí trong sổ**) để khi tìm thấy `need in seen` có thể lấy ngay chỉ số `i = seen[need]` trong $O(1)$ mà không cần tìm kiếm lại vị trí trong list.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

- `j = 0`: `amounts[0] = 900`, `need = -200` (không có) → `seen = {900: 0}`.
- `j = 1`: `amounts[1] = 350`, `need = 350` (không có trong `{900: 0}`) → `seen = {900: 0, 350: 1}`.
- `j = 2`: `amounts[2] = 1250`, `need = -550` (không có) → `seen[1250] = 2`.
- `j = 3`: `amounts[3] = 600`, `need = 100` (không có) → `seen[600] = 3`.
- `j = 4`: `amounts[4] = 350`, `need = 350` → **Có trong `seen`** (`seen[350] = 1`) → dừng ở `j = 4`, trả **`((1, 4), 5)`**.

## 6. Sổ có nhiều đơn cùng số tiền

- Khi `j = 4`, `seen[350]` đang là **`1`** (vị trí của đơn 350 đầu tiên).
- Nếu sổ có ba đơn `350` (ví dụ ở vị trí `1, 4, 7`), hàm trả cặp **`(1, 4)`** vì dừng ngay tại đơn thứ hai (`j = 4`).

## 7. Độ phức tạp, so với hai con trỏ

- Sau khi sửa dùng `dict`: Thời gian trung bình $O(n)$, bộ nhớ phụ $O(n)$.
- **Vì sao không xếp sổ rồi dùng hai con trỏ**: Sắp xếp lại sổ tốn $O(n \log n)$ và làm mất vị trí gốc `0..n-1` của các đơn trong sổ kế toán (hoặc phải lưu thêm mảng cặp `(số_tiền, chỉ_số_gốc)` và trả về vị trí theo sổ gốc). Dùng bảng băm vừa giữ nguyên vị trí gốc, vừa đạt $O(n)$ trong một lượt duyệt.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `find_two_deposits([], 1500)` | `(None, 0)` | `(None, 0)` |
| `find_two_deposits([900], 1800)` | `(None, 1)` | `(None, 1)` |
| `find_two_deposits([350, 350], 700)` | `((0, 1), 2)` | `((0, 1), 2)` |
| `find_two_deposits([900, 350, 1250], 1800)` | `(None, 3)` | `(None, 3)` |
| `find_two_deposits([900, 350, 1250], 5000)` | `(None, 3)` | `(None, 3)` |
