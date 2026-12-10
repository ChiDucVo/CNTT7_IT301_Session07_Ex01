# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | `head -> [ZM001] -> None` | `[ZM001]` |
| `add_last("ZM002")` | `head -> [ZM001] -> [ZM002] -> None` | **`[ZM001]`** (chưa được dời sang `ZM002`) |
| `add_last("ZM003")` | `head -> [ZM001] -> [ZM003] -> None` | **`[ZM001]`** |

Sau lệnh thứ hai `add_last("ZM002")`, `tail` vẫn đang trỏ tới node **`ZM001`** (vì nhánh `else` của `add_last` không cập nhật `self.tail`).

## 2. Vì sao ZM002 biến mất?

- Khi chạy `add_last("ZM003")`, vì `self.tail` vẫn đang trỏ tới `ZM001`, lệnh `self.tail.next = node` thực chất gán **`ZM001.next = [ZM003]`**, ghi đè mất liên kết cũ của `ZM001.next` (vốn đang trỏ sang `ZM002`).
- Sau lệnh đó, **không còn bất kỳ node hay con trỏ nào trỏ tới node `ZM002`** nữa, nên `ZM002` biến mất khỏi danh sách phát.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Cần thêm dòng **`self.tail = node`** vào cuối **nhánh `else:`** trong phương thức `add_last`:

```python
else:
    self.tail.next = node
    self.tail = node
```

## 4. head và tail của morning sau add_first("ZM010")

Trong mã hiện tại, trước khi gọi `morning.add_first("ZM010")`, danh sách đang rỗng (`head = None`, `tail = None`). Sau khi chạy `add_first("ZM010")`:
- `morning.head` trỏ tới node **`[ZM010]`**.
- `morning.tail` vẫn là **`None`** (vì `add_first` không xử lý trường hợp danh sách rỗng).

## 5. Vì sao self.tail.next = node báo AttributeError?

Khi chạy tiếp `morning.add_last("ZM011")`:
- `self.head` lúc này đang là `[ZM010]` (khác `None`) nên điều kiện `if self.head is None:` sai, chương trình nhảy vào nhánh `else:`.
- Trong nhánh `else`, dòng `self.tail.next = node` cố truy cập thuộc tính `.next` của `self.tail`, nhưng `self.tail` đang có giá trị **`None`** (`NoneType`) → ném lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Khi danh sách đang rỗng (`self.tail is None`), sau khi trỏ `self.head = node`, `add_first` phải cho `self.tail` trỏ luôn vào chính node mới đó (vì node duy nhất vừa là đầu vừa là cuối danh sách):

```python
if self.tail is None:
    self.tail = node
```

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

- Sau 4 lệnh thêm (`ZM001`, `ZM002`, `ZM003` bằng `add_last`, và `ZM000` bằng `add_first`), số bài in ra chỉ là `3` vì phương thức **`add_first` quên câu lệnh `self.size += 1`**, chỉ có `add_last` tăng `size`.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

- **Có, cả `add_first` và `add_last` đều vẫn đạt `O(1)`**:
  - `add_first` chỉ tạo 1 node mới, nối `.next` vào `self.head`, cập nhật `self.head` (và `self.tail` nếu rỗng), rồi tăng `self.size += 1` — số phép toán luôn cố định.
  - `add_last` nhờ luôn giữ con trỏ `self.tail` trỏ đúng tới node cuối cùng nên nối trực tiếp qua `self.tail.next = node` và dời `self.tail = node` trong thời gian cố định, không cần duyệt danh sách từ `head`.
