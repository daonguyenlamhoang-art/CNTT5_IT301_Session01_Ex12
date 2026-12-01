# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | complexity: str | 1 trong 5 chuỗi chuẩn trong SUPPORTED ("O(1)", "O(log n)", "O(n)", "O(n log n)", "O(n^2)") | Bẫy 1 (thừa khoảng trắng, o/N, dấu ²): vẫn trả về đúng dạng chuẩn. Bẫy 2 (không hỗ trợ như "O(n^3)", "O(2^n)"): trả về None |
| `estimate_steps(complexity, n)` | complexity: str, n: int | số bước ước lượng kiểu int (ít nhất là 1) | Bẫy 1: chuẩn hóa rồi tính bình thường. Bẫy 2 (không hỗ trợ): None. Bẫy 3 (n = 1): O(log n) và O(n log n) vẫn trả về 1. Bẫy 4 (n <= 0): None. Bẫy 5 (n rất lớn như 2.000.000): trả về số nguyên int chính xác (vd 4000000000000) |
| `growth_ratio(complexity, n1, n2)` | complexity: str, n1: int, n2: int | float là số bước n2 chia số bước n1, làm tròn 1 chữ số thập phân | Bẫy 1: chuẩn hóa rồi tính bình thường. Bẫy 2 (không hỗ trợ) hoặc Bẫy 4 (n1 <= 0 hoặc n2 <= 0): trả về None. Bẫy 3 (n1 = 1 hoặc n2 = 1): vẫn chia được vì số bước ít nhất là 1 |
| `fits_window(complexity, n, steps_per_second, seconds)` | complexity: str, n: int, steps_per_second: int, seconds: int | chuỗi str báo "Kịp: cần khoảng ... bước, khung giờ cho phép ... bước." hoặc "Không kịp: cần khoảng ... bước, vượt ... bước." | Bẫy 1: chuẩn hóa rồi tính. Bẫy 2 (không hỗ trợ): "Không hỗ trợ độ phức tạp <chuỗi đã bỏ khoảng trắng hai đầu>." Bẫy 3 (n = 1): tính với 1 bước. Bẫy 4 (n <= 0): "Số lượng dữ liệu phải lớn hơn 0." Bẫy 5 (số rất lớn): tính và trừ chính xác bằng số nguyên int |

## 2. Các bước chuẩn hóa

Thứ tự các bước trong normalize(complexity):
- Bước 1: Bỏ mọi khoảng trắng trong chuỗi.
- Bước 2: Đổi ký tự ² thành ^2.
- Bước 3: Chuyển hết sang chữ thường, sau đó nếu ký tự đầu là o thì đổi thành O.
- Bước 4: So khớp với từng chuỗi trong SUPPORTED (sau khi bỏ khoảng trắng), khớp thì trả về dạng chuẩn trong SUPPORTED, không khớp thì trả về None.

| Cách viết | Sau bước 1 | Sau bước 2 | Sau bước 3 | Kết quả |
|---|---|---|---|---|
| " o(log N) " | "o(logN)" | "o(logN)" | "O(logn)" | "O(log n)" |
| "O( n log n )" | "O(nlogn)" | "O(nlogn)" | "O(nlogn)" | "O(n log n)" |
| "O(n²)" | "O(n²)" | "O(n^2)" | "O(n^2)" | "O(n^2)" |

## 3. Mã giả của estimate_steps; vì sao dùng halvings

```text
Hàm estimate_steps(complexity, n):
    standard = normalize(complexity)
    Nếu standard là None hoặc n <= 0:
        Trả về None

    Nếu standard == "O(1)":
        steps = 1
    Ngược lại nếu standard == "O(log n)":
        steps = halvings(n)
    Ngược lại nếu standard == "O(n)":
        steps = n
    Ngược lại nếu standard == "O(n log n)":
        steps = n * halvings(n)
    Ngược lại (standard == "O(n^2)"):
        steps = n * n

    Nếu steps < 1:
        steps = 1
    Trả về steps
```

Vì sao dùng lại halvings thay vì tự tính log:
- Hàm halvings chỉ dùng phép chia nguyên // 2 nên luôn trả về số nguyên int chính xác, không bị sai số dấu phẩy động như math.log (kiểu float), và khớp đúng với định nghĩa số lần chia đôi trong bài học.
- Với n rất lớn, tính bằng số nguyên Python không bị mất chính xác như float, lại tái sử dụng hàm có sẵn nên code gọn và không vi phạm yêu cầu đề.

## 4. growth_ratio của O(n) và O(log n)

- Với O(n): theo bảng số bước, n1 tốn n1 bước và n2 tốn n2 bước (khi n1, n2 >= 1). Vì vậy tỉ lệ tăng là n2 / n1 luôn, n tăng bao nhiêu lần thì số bước tăng đúng bấy nhiêu lần (ví dụ từ 1.000 lên 10.000 là tăng 10.0 lần).
- Với O(log n): số bước là số lần chia đôi n, nên khi n tăng gấp nhiều lần thì số bước chỉ tăng thêm một lượng rất nhỏ. Ví dụ n tăng 10 lần từ 1.000 lên 10.000 thì halvings chỉ tăng từ 9 lên 13, tỉ lệ là 13 / 9 = 1.4 (gần 1). Vì log tăng chậm nên số bước của n2 và n1 chênh nhau ít, dẫn tới tỉ lệ gần 1.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | O(log n) | Mỗi lượt vòng while chia đôi n (n = n // 2) cho đến khi còn 1 nên chạy khoảng log2(n) lượt |
| `estimate_steps` | O(log n) | normalize chỉ so 5 chuỗi cố định nên O(1); nhánh O(1), O(n), O(n^2) chỉ làm 1 phép tính nên O(1); nhánh O(log n) và O(n log n) gọi halvings(n) tốn O(log n), nên tổng thời gian xấu nhất là O(log n) |

Vì sao công cụ ước lượng O(n²) với n = 2.000.000 vẫn chạy tức thì:
Vì hàm estimate_steps không chạy thật 4.000.000.000.000 vòng lặp của báo cáo, mà chỉ thực hiện đúng 1 phép nhân số nguyên n * n (2000000 * 2000000) để tính con số ước lượng. Phép nhân này tốn O(1) nên máy tính ra kết quả ngay lập tức.
