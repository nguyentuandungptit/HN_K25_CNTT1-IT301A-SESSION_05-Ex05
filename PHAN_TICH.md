# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem số dư và khoản chi lớn nhất** | Chọn menu `'1'` (`str`); dữ liệu ví `txs` (`list` các `[mã, loại, số tiền]`) | - Khi `len(txs) <= 500`:<br>`Số dư: <tiền> (tính bằng đệ quy, <n> giao dịch)`<br>`Khoản chi lớn nhất: <mã> <tiền>`<br>- Khi `len(txs) > 500` (Bẫy 1 — lịch sử dài):<br>`Số dư: <tiền> (tính bằng vòng lặp, <n> giao dịch)` (không gọi `largest_spend`) | - **Bẫy 1 (100.000 giao dịch)**: `balance` tự chuyển sang `net_loop`, xong dưới 2 giây, không `RecursionError`.<br>- **Bẫy 3 (không có khoản CHI / bằng nhau)**: `largest_spend` trả `None` -> in `Khoản chi lớn nhất: Không có`; nếu nhiều khoản CHI bằng nhau thì giữ khoản đứng trước. |
| **2. Nạp hoặc chi** | Chọn menu `'2'`; `kind_text` (`str`: `"NAP"`/`"CHI"`, không phân biệt hoa/thường, có thể dư khoảng trắng); `amount_text` (`str`: số nguyên dương) | `Đã ghi <mã>. Số dư: <tiền>` (ví dụ `Đã ghi ZP007. Số dư: 261.000đ`). Chi đúng bằng số dư vẫn hợp lệ (số dư về `0đ`). | - **Bẫy 4 (loại sai)**: `Lỗi: Loại phải là NAP hoặc CHI`<br>- **Bẫy 4 (số tiền `<= 0`, rỗng, số thực, chữ)**: `Lỗi: Số tiền phải là số nguyên dương`<br>- **Bẫy 4 (chi vượt số dư)**: `Lỗi: Số dư không đủ: còn <tiền>`<br>(Lịch sử `txs` giữ nguyên, chương trình không dừng). |
| **3. Nạp lịch sử dài (giả lập)** | Chọn menu `'3'` (`str`) | `Đã nạp lịch sử 20006 giao dịch.` (6 giao dịch mẫu + 20.000 giao dịch giả lập). | Sau khi nạp 20.006 giao dịch, chọn lại chức năng 1 dùng vòng lặp an toàn, không `RecursionError`. |
| **4. Đo đệ quy và vòng lặp** | Chọn menu `'4'` (`str`) | Bảng thời gian (`ms`) cho `n = 200, 400, 800` và dòng kết quả `Đệ quy với 5000 giao dịch: gặp RecursionError`. | `recursion_fails(5000)` bắt `RecursionError` và trả `True`, không làm văng chương trình. |
| **5. Thoát** | Chọn menu `'5'` (`str`) | `Đã đăng xuất ví. Tạm biệt!` và kết thúc vòng lặp. | — |
| **Menu không hợp lệ** | Chuỗi bất kỳ khác `'1'..'5'` (vd: `'abc'`, `''`, `'9'`) | — | **Bẫy 5**: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hiện lại menu. |

## 2. Luồng chương trình

1. Khởi tạo `txs = make_txs()` (6 giao dịch mẫu, số dư `411.000đ`).
2. Lặp vô hạn (`while True`):
   - In menu chính (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `total, method = balance(txs)` (`net_rec` nếu `len(txs) <= 500`, ngược lại `net_loop`). In số dư và cách tính. Nếu `method == "đệ quy"`, gọi `largest_spend(txs)` để in khoản chi lớn nhất (hoặc `Không có` nếu `None`).
   - Nếu `choice == "2"`: nhập `kind_text`, `amount_text`; gọi `add_tx(txs, kind_text, amount_text)` trong `try/except ValueError`. Nếu hợp lệ in mã và số dư mới; nếu lỗi in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gán `txs = make_txs() + make_big_txs(20000)` và in tổng số giao dịch (`20006`).
   - Nếu `choice == "4"`: gọi `benchmark((200, 400, 800))` để in bảng thời gian theo ms và gọi `recursion_fails(5000)` để kiểm tra `RecursionError`.
   - Nếu `choice == "5"`: in `Đã đăng xuất ví. Tạm biệt!` và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch (`txs = [["ZP001", "NAP", 500000], ["ZP002", "CHI", 45000], ["ZP003", "CHI", 120000]]`):

```text
Đỉnh stack (khung sâu nhất)
┌──────────────────────────────────────────────────────────┐
│ net_rec(txs, i=3)  -> i >= len(txs) -> return 0          │
├──────────────────────────────────────────────────────────┤
│ net_rec(txs, i=2)  -> delta = -120000                    │
│                       chờ -120000 + net_rec(txs, 3)      │  ==> trả về -120000
├──────────────────────────────────────────────────────────┤
│ net_rec(txs, i=1)  -> delta = -45000                     │
│                       chờ -45000 + net_rec(txs, 2)       │  ==> trả về -165000
├──────────────────────────────────────────────────────────┤
│ net_rec(txs, i=0)  -> delta = +500000                    │
│                       chờ 500000 + net_rec(txs, 1)       │  ==> trả về 335000
└──────────────────────────────────────────────────────────┘
Đáy stack (lời gọi ban đầu)
```

- **Số khung cùng lúc với `n` giao dịch, bộ nhớ phụ:** Có tối đa **`n + 1` khung** (`i = 0, 1, ..., n`) nằm đồng thời trên call stack trước khi chạm điều kiện dừng `i >= len(txs)`. Vì truyền `txs` theo tham chiếu và dịch chuyển bằng chỉ số `i` (không cắt list), mỗi khung chỉ tốn `O(1)` bộ nhớ, nên tổng bộ nhớ phụ của `net_rec` là **`O(n)`**.
- **`sys.getrecursionlimit()` trên máy của bạn:** **`1000`**.
- **Vì sao 5.000 giao dịch gây `RecursionError`:** Để tính `net_rec` trên 5.000 giao dịch cần **5.001 khung đệ quy** liên tiếp (cộng thêm các khung của hàm gọi như `recursion_fails`, `main`), vượt xa ngưỡng `1000` khung tối đa mà Python cho phép, nên trình thông dịch ném ngoại lệ `RecursionError: maximum recursion depth exceeded`.

## 4. Đệ quy và vòng lặp

**Phiên bản Python, máy đo:** Python `3.14.10`, Linux x86_64 (`AMD Ryzen 5 7520U with Radeon Graphics`).

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | 0.040 | 0.009 |
| 400 | 0.080 | 0.017 |
| 800 | 0.185 | 0.035 |

*(Kết quả thử 5.000 giao dịch trên máy đo: `Đệ quy với 5000 giao dịch: gặp RecursionError`.)*

| Tiêu chí | Đệ quy (`net_rec`) | Vòng lặp (`net_loop`) |
|---|---|---|
| **Thời gian** | `O(n)`, nhưng chậm hơn khoảng **4–5 lần** do chi phí tạo/hủy call frame và gọi hàm ở mỗi phần tử (0.185 ms so với 0.035 ms tại `n = 800`). | `O(n)`, nhanh hơn rõ rệt vì chỉ tăng biến đếm và cộng dồn trực tiếp trong một khung hàm duy nhất. |
| **Bộ nhớ phụ** | `O(n)` do phải giữ `n + 1` khung trên call stack. | `O(1)` vì chỉ dùng biến tích lũy `total` và biến lặp. |
| **An toàn với lịch sử dài** | Không an toàn: vượt giới hạn đệ quy (`1000`) sẽ ném `RecursionError` (vỡ ứng dụng nếu không chặn bằng `RECURSION_SAFE`). | An toàn: xử lý `20.000` hay `100.000` giao dịch bình thường, chạy `100.000` giao dịch dưới 2 giây. |

**Vì sao không tăng giới hạn đệ quy (`sys.setrecursionlimit`):**
1. **Không giải quyết gốc rễ bộ nhớ `O(n)`:** Tăng giới hạn chỉ cho phép tạo thêm khung Python trên ngăn xếp C của hệ điều hành; khi lịch sử đủ lớn, tiến trình có thể tràn stack cấp OS và sập đột ngột (`Segmentation fault`) thay vì báo `RecursionError` có thể kiểm soát.
2. **Chỉ trì hoãn lỗi theo quy mô dữ liệu:** Tài khoản cửa hàng có thể tăng từ `20.000` lên `100.000` hoặc hàng triệu giao dịch, khiến mọi ngưỡng tĩnh đặt ra đều có nguy cơ bị vượt qua.
3. **Hiệu năng kém hơn:** Bản đệ quy vốn chậm hơn vòng lặp nhiều lần và không hỗ trợ tail-call optimization trong CPython, nên vòng lặp là lựa chọn đúng đắn cả về tốc độ lẫn độ tin cậy cho dữ liệu dài.
