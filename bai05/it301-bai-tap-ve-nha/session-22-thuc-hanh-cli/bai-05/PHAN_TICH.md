# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không cần nhập | In từng phụ kiện `<i>. <mã> | <tên> | <giá>` và dòng `Có <n> phụ kiện` | Không có (`Có 0 phụ kiện` nếu rỗng) |
| 2. Ghép vừa đúng ngân sách | `budget`: `str` (`1.000` đến `50.000.000`, cho phép dấu chấm) | Tìm thấy: `<ngân sách>: <mã1> <tên1> (<giá1>) + <mã2> <tên2> (<giá2>), <s> bước`. Không thấy: `<ngân sách>: không có hai món nào vừa đúng, <s> bước` | Không ghép một món với chính nó (`180.000đ` với 1 món `90.000đ` báo không có sau 7 bước). Hai món cùng giá (`500.000đ` -> `FS207` + `FS209`) hợp lệ. Số tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 3. Ghép sát ngân sách nhất | `budget`: `str` (`1.000` đến `50.000.000`) | `<ngân sách>: <cặp>, còn dư <số tiền>` (tổng lớn nhất không vượt ngân sách; bằng nhau giữ cặp gặp trước) | Ngân sách nhỏ hơn tổng hai món rẻ nhất, danh mục rỗng hoặc chỉ có 1 món: `<ngân sách>: không đủ mua hai món`. Số tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 4. Thêm phụ kiện | `price_text`: `str`, `code`: `str`, `name`: `str` | Chèn đúng chỗ theo `(giá, mã)`, cập nhật `codes` và in `Đã thêm <MÃ> ở vị trí <i>` (từ 1) | Giá sai: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000`. Mã sai: `Lỗi: Mã phụ kiện phải có dạng FS và 3 chữ số`. Trùng mã: `Lỗi: Mã phụ kiện đã có: <MÃ>`. Tên rỗng hoặc > 40 ký tự: `Lỗi: Tên phụ kiện phải có từ 1 đến 40 ký tự`. Dữ liệu sai thì danh mục giữ nguyên |
| 5. Thoát / Menu sai | `choice`: `str` (`1..5`) | Chọn `5`: `Danh mục có <n> phụ kiện. Tạm biệt!` và thoát | Ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `catalog = make_catalog()` (8 phụ kiện đã xếp theo `(giá, mã)`) và tập mã `codes = {item[1] for item in catalog}`.
2. Lặp vô hạn in `show_menu()` và đọc `choice`:
   - `1`: duyệt `catalog` in danh mục đánh số từ 1 và `Có <n> phụ kiện`.
   - `2`: đọc ngân sách, kiểm tra bằng `check_amount`, gọi `exact_pair(catalog, budget)`, in cặp ghép (hoặc không có) kèm số bước.
   - `3`: đọc ngân sách, kiểm tra bằng `check_amount`, gọi `closest_pair(catalog, budget)`, in cặp sát nhất + tiền dư (hoặc không đủ mua hai món).
   - `4`: đọc giá, mã, tên; gọi `add_item(catalog, codes, ...)` (nếu hợp lệ chèn vào đúng vị trí bằng `bisect_left` và `insert`, in vị trí `pos + 1`); nếu lỗi `ValueError` in `Lỗi: ...` và không đổi danh mục.
   - `5`: in `Danh mục có <n> phụ kiện. Tạm biệt!` và thoát.
   - Khác `1..5`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Các bước, lưu đồ của exact_pair; chạy tay

**Các bước `exact_pair(catalog, budget)`:**
- **B1**: Đặt `lo = 0`, `hi = len(catalog) - 1`, `steps = 0`.
- **B2**: Kiểm tra `lo < hi`. Nếu sai, tới B6 (trả `(None, steps)`).
- **B3**: Tăng `steps += 1`, tính `total = catalog[lo][0] + catalog[hi][0]`.
- **B4**: Nếu `total == budget`, trả về `((catalog[lo], catalog[hi]), steps)`.
- **B5**: Nếu `total < budget` thì `lo += 1`, ngược lại `hi -= 1`; quay lại B2.
- **B6**: Trả về `(None, steps)`.

```text
[Bắt đầu] -> [lo = 0, hi = n - 1, steps = 0] -> <lo < hi?> --Không--> [Trả (None, steps)]
                                                   | Có
                                                   v
                             [steps += 1; total = p[lo] + p[hi]]
                                                   |
                         +-------------------------+-------------------------+
                         | total == budget         | total < budget          | total > budget
                         v                         v                         v
            [Trả ((c[lo], c[hi]), steps)]      [lo += 1]                 [hi -= 1]
                                                   |                         |
                                                   +------------+------------+
                                                                |
                                                         (quay lại <lo < hi?>)
```

**Chạy tay trên danh mục mẫu với ngân sách `800.000đ`:**

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (`90.000đ`) | 7 (`890.000đ`) | `980.000đ` | Lớn hơn `800.000đ` | `hi` xuống 6 |
| 2 | 0 (`90.000đ`) | 6 (`650.000đ`) | `740.000đ` | Nhỏ hơn `800.000đ` | `lo` lên 1 |
| 3 | 1 (`150.000đ`) | 6 (`650.000đ`) | `800.000đ` | Bằng `800.000đ` | Dừng, trả `(FS201, FS202), 3 bước` |

**Chạy tay trên danh mục mẫu với ngân sách `180.000đ`:**

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (`90.000đ`) | 7 (`890.000đ`) | `980.000đ` | Lớn hơn `180.000đ` | `hi` xuống 6 |
| 2 | 0 (`90.000đ`) | 6 (`650.000đ`) | `740.000đ` | Lớn hơn `180.000đ` | `hi` xuống 5 |
| 3 | 0 (`90.000đ`) | 5 (`490.000đ`) | `580.000đ` | Lớn hơn `180.000đ` | `hi` xuống 4 |
| 4 | 0 (`90.000đ`) | 4 (`390.000đ`) | `480.000đ` | Lớn hơn `180.000đ` | `hi` xuống 3 |
| 5 | 0 (`90.000đ`) | 3 (`250.000đ`) | `340.000đ` | Lớn hơn `180.000đ` | `hi` xuống 2 |
| 6 | 0 (`90.000đ`) | 2 (`250.000đ`) | `340.000đ` | Lớn hơn `180.000đ` | `hi` xuống 1 |
| 7 | 0 (`90.000đ`) | 1 (`150.000đ`) | `240.000đ` | Lớn hơn `180.000đ` | `hi` xuống 0 (`lo == hi`, dừng -> `None, 7 bước`) |

## 4. Vì sao bỏ được một món

- **Danh mục phải có tính chất đã sắp xếp tăng dần theo giá**: với mọi chỉ số `lo < k < hi`, ta có `giá[lo] <= giá[k] <= giá[hi]`.
- Khi `giá[lo] + giá[hi] < budget`: món ở `lo` ghép với món đắt nhất còn lại (`hi`) vẫn chưa đủ `budget`, nên ghép với bất kỳ món `k` nào nhỏ hơn `hi` chắc chắn càng nhỏ hơn `budget`. Vì vậy có thể **bỏ hẳn `lo`** (tăng `lo += 1`).
- Khi `giá[lo] + giá[hi] > budget`: món ở `hi` ghép với món rẻ nhất còn lại (`lo`) đã vượt `budget`, nên ghép với bất kỳ món `k` nào lớn hơn `lo` chắc chắn càng vượt `budget`. Vì vậy có thể **bỏ hẳn `hi`** (giảm `hi -= 1`).

## 5. Thiết kế closest_pair; chạy tay 1.000.000đ

- **Thiết kế `closest_pair(catalog, budget)`**: dùng hai con trỏ `lo = 0`, `hi = len(catalog) - 1`, lưu `best_pair = None` và `best_sum = -1`.
  - Khi `total > budget`: tổng vượt ngân sách nên giảm `hi -= 1` để hạ tổng (không cập nhật kỷ lục).
  - Khi `total <= budget`: cặp `(lo, hi)` hợp lệ; nếu `total > best_sum` (so sánh chặt để giữ cặp gặp trước khi bằng tổng) thì ghi kỷ lục `best_sum = total`, `best_pair = (catalog[lo], catalog[hi])`. Sau đó **tăng `lo += 1`** (nếu `total == budget` có thể trả về luôn vì đã đạt tối ưu tuyệt đối) để thử tăng tổng lên gần `budget` hơn nữa; mọi cặp với `lo` và chỉ số nhỏ hơn `hi` đều cho tổng nhỏ hơn `total` hiện tại nên không thể tốt hơn kỷ lục vừa xét.

**Chạy tay `closest_pair` với ngân sách `1.000.000đ`:**

| Bước | lo | hi | Tổng | So với `1.000.000đ` | Kỷ lục (`best_pair`, `best_sum`) | Dịch |
|---|---|---|---|---|---|---|
| 1 | 0 (`90.000đ`) | 7 (`890.000đ`) | `980.000đ` | `<= 1.000.000đ` | `(FS204, FS205)`, `980.000đ` | `lo` lên 1 |
| 2 | 1 (`150.000đ`) | 7 (`890.000đ`) | `1.040.000đ` | `> 1.000.000đ` | Giữ `(FS204, FS205)`, `980.000đ` | `hi` xuống 6 |
| 3 | 1 (`150.000đ`) | 6 (`650.000đ`) | `800.000đ` | `<= 1.000.000đ` | Không vượt `980.000đ`, giữ nguyên | `lo` lên 2 |
| 4 | 2 (`250.000đ`) | 6 (`650.000đ`) | `900.000đ` | `<= 1.000.000đ` | Không vượt `980.000đ`, giữ nguyên | `lo` lên 3 |
| 5 | 3 (`250.000đ`) | 6 (`650.000đ`) | `900.000đ` | `<= 1.000.000đ` | Không vượt `980.000đ`, giữ nguyên | `lo` lên 4 |
| 6 | 4 (`390.000đ`) | 6 (`650.000đ`) | `1.040.000đ` | `> 1.000.000đ` | Giữ nguyên | `hi` xuống 5 |
| 7 | 4 (`390.000đ`) | 5 (`490.000đ`) | `880.000đ` | `<= 1.000.000đ` | Không vượt `980.000đ`, giữ nguyên | `lo` lên 5 (`lo == hi`, dừng) |

Kết quả: `FS204 Dán màn hình (90.000đ) + FS205 Tai nghe không dây (890.000đ)`, còn dư `20.000đ`.

## 6. Big-O

| Thao tác | Cách mới | Bản thử mọi cặp | Giải thích |
|---|---|---|---|
| `exact_pair` | `O(n)` | `O(n^2)` | Hai con trỏ mỗi bước tiến `lo` hoặc lùi `hi` 1 đơn vị nên lặp tối đa `n - 1` lần; thử mọi cặp tốn `n(n - 1)/2` lần. |
| `closest_pair` | `O(n)` | `O(n^2)` | Tương tự `exact_pair`, duyệt hai đầu vào giữa trong một vòng `while` tối đa `n - 1` bước, bộ nhớ phụ `O(1)`. |
| `add_item` | `O(n)` | — | `bisect_left` tìm vị trí chèn mất `O(log n)`, kiểm tra trùng mã trong `set` mất `O(1)`, nhưng `catalog.insert(pos, item)` dịch chuyển các phần tử sau nên tốn `O(n)` trong trường hợp xấu nhất. |
