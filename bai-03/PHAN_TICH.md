
# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng              | Dữ liệu nhập (kiểu)                                                 | Kết quả in ra khi hợp lệ                                  | Thông báo trong các bẫy                                                                                                           |
| ------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Xem toàn bộ danh sách | Lựa chọn menu phụ (str hoặc int)                                    | Danh sách mã khách và tổng số khách                    | Lựa chọn không hợp lệ nếu nhập sai menu phụ                                                                                   |
| Xem một trang 3 khách  | Lựa chọn menu phụ, vị trí bắt đầu (str, sau đó kiểm tra int) | Hiển thị tối đa 3 khách, kèm vị trí của từng khách | Vị trí không hợp lệ nếu vị trí nhỏ hơn 1 hoặc lớn hơn số khách hiện tại                                              |
| Khách đặt cọc        | Mã khách (str)                                                        | Thông báo đã nhận cọc và vị trí cuối cùng          | Mã khách sai định dạng hoặc mã khách đã tồn tại                                                                           |
| Chèn khách ưu tiên   | Mã khách (str), vị trí (str, sau đó kiểm tra int)                | Thông báo mã khách được chèn và vị trí mới        | Mã sai định dạng, mã đã tồn tại hoặc vị trí không nằm trong khoảng 1 đến n + 1. Phải kiểm tra mã trước vị trí |
| Hủy suất theo vị trí | Vị trí (str, sau đó kiểm tra int)                                  | Thông báo mã khách đã bị hủy và vị trí bị hủy    | Danh sách rỗng hoặc vị trí không nằm trong khoảng 1 đến n                                                                   |
| Thoát                   | Lựa chọn menu chính                                                  | Thông báo thoát chương trình                            | Không có                                                                                                                            |
| Menu chính              | Lựa chọn từ 1 đến 5                                                | Thực hiện chức năng tương ứng                          | Lựa chọn không hợp lệ nếu nhập sai                                                                                             |

## 2. Luồng chương trình

**Bước 1: Khởi tạo**

- Tạo danh sách đặt cọc bằng `make_list()`.
- Danh sách ban đầu có 5 khách từ KH101 đến KH105.
- Khởi tạo `head`, `tail` và `size`.

**Bước 2: Hiển thị menu chính**

- In 5 chức năng.
- Nhận lựa chọn của người dùng.
- Kiểm tra lựa chọn và gọi chức năng tương ứng.

**Bước 3: Xử lý từng chức năng**

- Chức năng 1: Hiển thị menu phụ, cho phép xem toàn bộ danh sách hoặc xem một trang 3 khách.
- Chức năng 2: Nhập mã khách, kiểm tra định dạng và mã trùng, sau đó thêm khách vào cuối danh sách.
- Chức năng 3: Nhập mã khách, kiểm tra mã trước, sau đó kiểm tra vị trí và chèn khách vào vị trí được chọn.
- Chức năng 4: Nhập vị trí, kiểm tra danh sách và vị trí, sau đó hủy khách tại vị trí đó.
- Chức năng 5: Thông báo thoát và kết thúc chương trình.

**Bước 4: Quay lại menu**

- Sau khi xử lý xong một chức năng, hiển thị lại menu chính.
- Nếu dữ liệu nhập sai, thông báo lỗi và tiếp tục chương trình.
- Không để lỗi nhập liệu làm chương trình dừng đột ngột.

## 3. Sơ đồ con trỏ khi chèn, hủy

### 3.1. Chèn vào vị trí 1

Trước khi chèn:

```text
head
 |
 v
[A] -> [B] -> [C] -> None
                 ^
                tail
```

Chèn X vào vị trí 1:

```text
head
 |
 v
[X] -> [A] -> [B] -> [C] -> None
                         ^
                        tail
```

Thay đổi con trỏ:

- `new_node.next = head`.
- `head = new_node`.
- Nếu danh sách rỗng thì `tail = new_node`.
- Tăng `size` lên 1.

### 3.2. Chèn vào giữa

Chèn X vào vị trí 2.

Trước khi chèn:

```text
[A] -> [B] -> [C] -> None
```

Sau khi chèn:

```text
[A] -> [X] -> [B] -> [C] -> None
```

Thay đổi con trỏ:

- Tìm Node đứng trước vị trí cần chèn.
- `new_node.next = prev.next`.
- `prev.next = new_node`.
- Tăng `size` lên 1.
- `head` và `tail` không thay đổi.

### 3.3. Chèn vào vị trí n + 1

Trước khi chèn:

```text
head
 |
 v
[A] -> [B] -> [C] -> None
                 ^
                tail
```

Sau khi chèn X:

```text
head
 |
 v
[A] -> [B] -> [C] -> [X] -> None
                         ^
                        tail
```

Thay đổi con trỏ:

- `tail.next = new_node`.
- `tail = new_node`.
- Tăng `size` lên 1.

Nếu danh sách rỗng, Node mới vừa là `head` vừa là `tail`.

### 3.4. Hủy vị trí n

Trước khi hủy:

```text
head
 |
 v
[A] -> [B] -> [C] -> None
                 ^
                tail
```

Sau khi hủy Node C:

```text
head
 |
 v
[A] -> [B] -> None
        ^
       tail
```

Thay đổi con trỏ:

- Tìm Node đứng trước Node cần hủy.
- Gán `prev.next = None`.
- Cập nhật `tail = prev`.
- Giảm `size` đi 1.

Nếu danh sách chỉ có một Node, khi hủy Node đó phải cập nhật cả `head = None` và `tail = None`.

## 4. Số node đi qua và Big-O

Giả sử danh sách có n Node và vị trí cần thao tác là k, vị trí được tính từ 1.

| Phương thức   | Số node đi qua (vị trí k)                                                                   | Big-O |
| ---------------- | ----------------------------------------------------------------------------------------------- | ----- |
| `get(k)`       | k Node, từ head đến Node cần lấy                                                           | O(n)  |
| `insert_at(k)` | k - 1 Node để tìm Node đứng trước vị trí chèn; nếu k = 1 thì không cần duyệt     | O(n)  |
| `remove_at(k)` | k - 1 Node để tìm Node đứng trước vị trí cần hủy; nếu k = 1 thì không cần duyệt | O(n)  |
| `page(start)`  | start - 1 Node để đến vị trí bắt đầu, sau đó duyệt tối đa 3 Node                  | O(n)  |

Giải thích:

- `get
