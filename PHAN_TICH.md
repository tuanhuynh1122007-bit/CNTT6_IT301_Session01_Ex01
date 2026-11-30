# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Danh sách `today` có `len(orders) = 4` (chỉ số hợp lệ từ `0` đến `3`).
- Với điều kiện `while i < len(orders) - 1:` (tức `i < 3`), biến `i` chỉ chạy qua các giá trị: **`0`, `1`, `2`**. Khi `i` tăng lên `3`, điều kiện `3 < 3` sai nên vòng lặp dừng.
- Đơn ở vị trí cuối (`i = 3`) là **`{"code": "DH1004", "status": "Đang giao"}`** không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week`:
- `week[0]`: `{"code": "DH0901", "status": "Đã giao"}`
- `week[1]`: `{"code": "DH0902", "status": "Đã hủy"}`
- `week[2]`: `{"code": "DH0903", "status": "Đang giao"}`

Trạng thái ban đầu trước vòng lặp: `i = 0`, `checked = 0`, điều kiện lặp `i < 2`.

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | `week[0]` (`DH0901`, `"Đã giao"`) | Không phải `"Đã hủy"` nên `checked` tăng `0 -> 1`; mã khác `DH0903` nên `i` tăng `0 -> 1` (giá trị `i`, `checked` ghi nhận cuối lượt). |
| 2 | 1 | 1 | `week[1]` (`DH0902`, `"Đã hủy"`) | Gặp `"Đã hủy"` nên thực thi `continue`, bỏ qua cả `checked += 1` và `i += 1`; sau lượt 2 `i` và `checked` giữ nguyên là `1`. |
| 3 | 1 | 1 | `week[1]` (`DH0902`, `"Đã hủy"`) | Vẫn vào với `i = 1`, tiếp tục gặp `continue`, bỏ qua `checked += 1` và `i += 1`; sau lượt 3 `i` vẫn là `1` và lặp lại mãi. |

- **Từ lượt nào trở đi giá trị của `i` không còn thay đổi:** Từ **lượt 2** trở đi (sau lượt 2, lượt 3, ...), giá trị của `i` luôn giữ nguyên là `1`.
- **Vì sao vòng lặp không dừng:** Khi `i = 1`, `week[1]` có trạng thái `"Đã hủy"` nên nhánh `if` gọi `continue`, nhảy thẳng về đầu vòng `while i < len(orders) - 1` mà bỏ qua lệnh `i += 1`. Do `i` mãi bằng `1` và điều kiện `1 < 2` luôn đúng, vòng lặp bị kẹt vô hạn tại `week[1]` (`DH0902`) và không bao giờ kết thúc.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là lệnh **`continue`** trong nhánh `if orders[i]["status"] == "Đã hủy":` (dòng 11 của mã nguồn ban đầu).
- Viết lại điều kiện lặp và phần thân vòng lặp để ở mọi lượt (không `return`), biến `i` đều tăng và mọi đơn đọc qua đều được cộng vào `checked`:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
return None, checked
```

## 4. Đơn đã hủy có được cộng vào checked không

- **Không.** Trong mã hiện tại, lệnh `checked += 1` nằm **sau** câu lệnh `if orders[i]["status"] == "Đã hủy": continue`. Vì vậy khi gặp đơn `"Đã hủy"`, lệnh `continue` nhảy ngay sang lượt lặp mới trước khi `checked += 1` kịp thực thi, khiến đơn đã hủy không được tính vào `checked`.
- Cần đặt `checked += 1` ở đầu thân vòng lặp (trước khi kiểm tra `"Đã hủy"`) để tuân thủ quy ước "mỗi đơn được đọc tính là 1, kể cả đơn bị bỏ qua".

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` trên danh sách `week` phải trả về **`(None, 3)`**.
- **Vì sao không được trả về vị trí `1`:**
  - Theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` coi như không có, nên kết quả vị trí phải là `None` chứ không được trả về chỉ số `1` trong danh sách.
  - Vì `DH0902` bị bỏ qua và thuật toán tiếp tục kiểm tra nốt đơn cuối `DH0903` ở vị trí `2` trước khi kết thúc danh sách, tổng số đơn đã đọc là `3`, nên giá trị trả về đúng là `(None, 3)`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với khách có $n$ đơn ($n \ge 1$):
- **Trường hợp tốt nhất:** số đơn đã xét là **`1`** (khi đơn cần tìm nằm ngay ở vị trí đầu tiên `i = 0` và không ở trạng thái `"Đã hủy"`). *(Với $n = 0$, danh sách rỗng có số đơn đã xét là `0`.)*
- **Trường hợp xấu nhất:** số đơn đã xét là **`n`** (phải đọc toàn bộ danh sách).
- **Trường hợp xấu nhất xảy ra khi** thuật toán phải duyệt hết cả $n$ đơn, tức một trong các tình huống:
  1. Mã cần tìm **không có** trong danh sách;
  2. Đơn hợp lệ cần tìm nằm ở **vị trí cuối cùng** (`i = n - 1`);
  3. Mã cần tìm nằm ở một đơn có trạng thái **`"Đã hủy"`** (nên bị bỏ qua và phải xét tiếp đến hết danh sách).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `week = [{"code": "DH0901", "status": "Đã giao"}, {"code": "DH0902", "status": "Đã hủy"}, {"code": "DH0903", "status": "Đang giao"}]`, `code = "DH0903"` (kiểm chứng đơn cuối đứng sau đơn `"Đã hủy"` và vòng lặp dừng) | `(2, 3)` | `(2, 3)` |
| Mã không có | `today = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã giao"}, {"code": "DH1003", "status": "Chờ lấy hàng"}, {"code": "DH1004", "status": "Đang giao"}]`, `code = "DH9999"` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `orders = []`, `code = "DH1001"` | `(None, 0)` | `(None, 0)` |

Kiểm tra bổ sung bằng `python tra_cuu.py` và `python kiem_tra.py`:
- `find_order(today, "DH1002")` -> `(1, 2)`
- `find_order(today, "DH1004")` -> `(3, 4)`
- `find_order(week, "DH0902")` -> `(None, 3)`
- `python kiem_tra.py` -> đạt `5/5` mục.
