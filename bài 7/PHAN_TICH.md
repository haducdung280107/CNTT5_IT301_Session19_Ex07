# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

`keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]`, `target = "KH03"`, khởi tạo `ket_qua = 7`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `"KH03"` | 7 | Gặp `== target`, trả ngay `3` |

Kết quả mã hiện tại: `3`. Đúng phải là: `1` (chỉ số đầu tiên của nhóm `"KH03"`).

## 2. Lỗi làm thiếu đơn

Dòng `if keys[mid] == target: return mid` làm hàm dừng sớm ở phần tử giữa nhóm `"KH03"` thay vì tiếp tục dò sang trái. Lỗi này trái với bước B3 của giải thuật vị trí chèn (không có nhánh dừng khi bằng nhau; phải ghi `ket_qua = mid` rồi đặt `hi = mid - 1`). Tra `KH01` vẫn đúng vì `"KH01"` chỉ xuất hiện một lần tại chỉ số `0`.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

`insert_position(keys, "KH07")` trả `5`.

- Vòng 1: `i = 5`, `keys[5] = "KH07"` -> lấy `GH10160`, `i = 6`.
- Vòng 2: `i = 6`, `keys[6] = "KH07"` -> lấy `GH10194`, `i = 7`.
- Vòng 3: `i = 7`, kiểm tra `keys[7] == "KH07"` -> `IndexError: list index out of range`.

## 4. Lỗi IndexError và điều kiện while đúng

`IndexError` chỉ xảy ra khi khách có đơn ở cuối list (hoặc khi `insert_position` trả `len(keys)` vì khách lớn hơn mọi mã), vì sau khi lấy phần tử cuối cùng `i` tăng lên `len(orders)`.

Điều kiện đúng:
```python
while i < len(orders) and keys[i] == customer:
```
## 5. Chạy tay bản đã sửa

`keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]`, `target = "KH03"`, khởi tạo `ket_qua = 7`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `"KH03"` | 3 | `keys[3] >= "KH03"`, cập nhật `ket_qua = 3`, `hi = 2` |
| 2 | 0 | 2 | 1 | `"KH03"` | 1 | `keys[1] >= "KH03"`, cập nhật `ket_qua = 1`, `hi = 0` |
| 3 | 0 | 0 | 0 | `"KH01"` | 1 | `keys[0] < "KH03"`, cập nhật `lo = 1` |

Vòng lặp kết thúc (`lo > hi`), trả `ket_qua = 1`.

## 6. Số bước của orders_of

Sau khi sửa, `orders_of` tốn $O(n + \log n + k) = O(n)$ bước: tạo `keys` tốn $O(n)$, `insert_position` tốn $O(\log n)$, vòng quét sang phải tốn $O(k)$ với $k$ là số đơn của khách. So với duyệt cả list (cũng $O(n)$), cách này vẫn giữ độ phức tạp tuyến tính theo $n$ nhưng định vị trực tiếp biên trái nhờ tìm kiếm nhị phân.

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Dùng `left = insert_position(keys, customer)` và `right = insert_position(keys, upper_bound_key)` (với `upper_bound_key` là chặn trên ngay sau `customer`, tương đương `bisect_right`), công thức số đơn là:
```python
count = right - left
```
## 8. Bộ dữ liệu thử
Dữ liệu	Kết quả mong đợi	Kết quả sau khi sửa
orders = [], customer = "KH01"	[]	[]
orders mẫu, customer = "KH00"	[]	[]
orders mẫu, customer = "KH99"	[]	[]
orders mẫu, customer = "KH03"	['GH10047', 'GH10052', 'GH10088']	['GH10047', 'GH10052', 'GH10088']
orders mẫu, customer = "KH07"	['GH10160', 'GH10194']	['GH10160', 'GH10194']
