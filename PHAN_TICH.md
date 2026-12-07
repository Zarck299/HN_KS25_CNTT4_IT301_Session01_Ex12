# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

|                          Hàm                           | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ          | Trả về / báo lỗi trong các bẫy |
|--------------------------------------------------------|------------------------|----------------------------|--------------------------------|
| `normalize(complexity)`                                | complexity: str        | str: 1 trong các giá trị   | "None"                         |
                                                         |                        | chuẩn của SUPPORT          |                                |
| `estimate_steps(complexity, n)`                        | complexity: str, n: int| int: Số bước(tối thiểu=1)  | n<= 0; None; n = 1; O(log n) or|
|                                                        |                        |                            | O(n log n): 1                  |
| `growth_ratio(complexity, n1, n2)`                     | complexity: str, n: int| float: Làm tròn 1 số lẻ    | "None": "None"                 |
|                                                        | n2: int                |                            |                                |
| `fits_window(complexity, n, steps_per_second, seconds)`| complexity: str, n: int| str:"Kịp" hoặc "Không kịp" | n<=0: n phải lớn hơn 0         |
|                                                        |steps_per_second: int   |                            | Không hỗ trợ độ phức tạp này   |
|                                                        |second: int             |                            |                                |

## 2. Các bước chuẩn hóa

| Cách viết       | Sau bước 1     | Sau bước 2   | Sau bước 3   | Kết quả      |
|-----------------|----------------|--------------|--------------|--------------|
| `" o(log N) "`  |`" o(log n) "`  |`"o(log n)"`  |`"O(log n)"`  |`"O(log n)"`  |
| `"O( n log n )"`|`"O( n log n )"`|`"O(n log n)"`|`"O(n log n)"`|`"O(n log n)"`|
| `"O(n²)"`       | `"O(n^2)"`     | `"O(n^2)"`   | `"O(n^2)"`   | `"O(n^2)"`   |

## 3. Mã giả của estimate_steps; vì sao dùng halvings
- Mã giả `estimate_steps`:
  1.Nếu `n <= 0`: trả về `None`
  2.`norm = normalize(complexity)` -> nếu `None` trả về `None`
  3.`h = halvings(n)`
  4.Tính `steps` theo `norm`: `"O(1)"` -> `1`, `"O(log n)"` -> `h`, 
  `"O(n)"` -> `n`, `"O(n log n)"` -> `n * h`, `"O(n^2)"` -> `n * n`.
  5.Trả về `max(1, steps)` (đảm bảo `n = 1` vẫn có ít nhất `1` bước)
- Vì sao dùng `halvings`:
  + Nếu dùng "math.log" thì sẽ có thể xảy ra sai số với dấu phẩy, còn having là chia nguyên nên sẽ không bị
  + Có thể tái sử dụng hàm có sẵn

## 4. growth_ratio của O(n) và O(log n)
- `O(n)`:
  + Số bước tỉ lệ thuận với n(steps = n) nên khi đổi n1 -> n2 thì steps(n2)/steps(n1) luôn bằng n2/n1
=> Theo kịch bản chạy thử, nếu tăng n = 1000 lên n = 10000 thì tỉ lệ là n2/n1 = 10.0
- `O(log n)`:
  + Số bước tăng theo logarit,(số lần chia đôi tới khi 1) tăng rất chậm so với n
=> Khi n1 và n2 tăng đến 1 mức nhất định, số bước thay đổi rất ít nên tỉ số steps(n2)/steps(n1) tiệm cận về 1, 
theo bản chạy thử là 1.4 với n1 = 1000 và n2 = 10000

## 5. Độ phức tạp

| Hàm             | Thời gian | Bộ nhớ phụ | Lý do                                              |
|-----------------|-----------|------------|----------------------------------------------------|
| `halvings`      |O(log n)   |O(1)        | Chia đôi n dần cho đến khi còn 1, số lần lặp       |
|                 |           |            |khoảng log2(n) và chỉ dùng biến đếm/trạng thái      |
| `estimate_steps`|O(log n)   | O(1)       | Chuẩn hóa và tính công thức tốn O(1), bị chi phối  |
|                 |           |            |  bởi lời gọi halvings(n) mất O(log n)              |