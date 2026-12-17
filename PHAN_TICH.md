# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Mã ASCII: `'T' = 84`, `'X' = 88`, `'0' = 48`, `'1' = 49`.

| Ký tự | `h` của `TX1001` | `h` của `TX1010` |
|---|---|---|
| `'T'` (84) | `0 + 84 = 84` | `0 + 84 = 84` |
| `'X'` (88) | `84 + 88 = 172` | `84 + 88 = 172` |
| `'1'` (49) | `172 + 49 = 221` | `172 + 49 = 221` |
| `'0'` (48) | `221 + 48 = 269` | `221 + 48 = 269` |
| `'0'` / `'1'` | `269 + 48 = 317` | `269 + 49 = 318` |
| `'1'` / `'0'` | `317 + 49 = 366` | `318 + 48 = 366` |

- Chỉ số ô: `366 % 8 = 6` cho cả hai mã.
- **Vì sao hai mã cho cùng `h`:** Phép cộng có tính giao hoán, nên chỉ cộng mã ASCII các ký tự không phân biệt được thứ tự; mọi hoán vị của cùng tập ký tự đều ra cùng tổng `h = 366`.

## 2. Khoảng giá trị của `h` và số ô tối đa được dùng

Với mã gồm `TX` và 5 chữ số (`TX00000` đến `TX99999`, trong đó `'0' = 48`, `'9' = 57`):
- Giá trị nhỏ nhất (`TX00000`): $84 + 88 + 5 \times 48 = 412$.
- Giá trị lớn nhất (`TX99999`): $84 + 88 + 5 \times 57 = 457$.
- Khoảng giá trị của `h`: **$[412, 457]$** (chỉ có 46 giá trị khác nhau).
- Dù bảng có `32.768` ô, do `return h % 8` nên tối đa chỉ có **8 ô** (`0..7`) được dùng (kể cả bỏ `% 8` thì cũng chỉ tối đa 46 ô).

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

- Dòng **`return h % 8`** trong `_index` luôn ép chỉ số ô vào khoảng `0..7`, bỏ qua thuộc tính `self._capacity`.
- **Cách sửa:** Đổi thành **`return h % self._capacity`** (và tính `h = h * 31 + ord(ch)`).

## 4. Chạy tay hàm băm đúng (`h % 16`)

| Ký tự | `h % 16` của `TX1001` | `h % 16` của `TX1010` |
|---|---|---|
| `'T'` (84) | `(0 * 31 + 84) % 16 = 4` | `(0 * 31 + 84) % 16 = 4` |
| `'X'` (88) | `(4 * 31 + 88) % 16 = 212 % 16 = 4` | `(4 * 31 + 88) % 16 = 212 % 16 = 4` |
| `'1'` (49) | `(4 * 31 + 49) % 16 = 173 % 16 = 13` | `(4 * 31 + 49) % 16 = 173 % 16 = 13` |
| `'0'` (48) | `(13 * 31 + 48) % 16 = 451 % 16 = 3` | `(13 * 31 + 48) % 16 = 451 % 16 = 3` |
| `'0'` / `'1'` | `(3 * 31 + 48) % 16 = 141 % 16 = 13` | `(3 * 31 + 49) % 16 = 142 % 16 = 14` |
| `'1'` / `'0'` | `(13 * 31 + 49) % 16 = 452 % 16 = 4` | `(14 * 31 + 48) % 16 = 482 % 16 = 2` |

Hai mã **không còn chung ô**: `TX1001` vào ô `4`, còn `TX1010` vào ô `2`.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Chạy thử với `DriverTable(32768)` và 20.000 mã `TX00000`..`TX19999`:

| Chỉ số | Mã hiện tại (`h + ord`, `% 8`) | Sau khi sửa (`h * 31 + ord`, `% self._capacity`) |
|---|---|---|
| Số ô đang dùng | `8` ô | `7.982` ô |
| Ô dài nhất | **`2.506` cặp** | **`7` cặp** |
| Số lần so sánh trung bình mỗi lần `get` (khi tìm thấy) | **`1.250,5` cặp** | **`2,24` cặp** |

## 6. Tính đúng hay tốc độ

- `put` và `get` vẫn trả đúng tên vì cả hai đều dùng chung hàm `_index(code)` để xác định ô, rồi duyệt tuần tự trong ô đó để so khớp chính xác `pair[0] == code`.
- Lỗi hàm băm **không làm sai kết quả**, mà **làm chậm tốc độ** nghiêm trọng: các khóa dồn vào vài ô khiến thời gian tra cứu suy biến từ $O(1)$ trung bình thành $O(n)$.

## 7. Tăng số ô mà quên sửa dòng `return`

Nếu tăng `_capacity` từ `16` lên `32` mà vẫn giữ `return h % 8` (hoặc `return h % 16`), hàm băm vẫn chỉ trả về chỉ số trong phạm vi cũ (`0..7` hoặc `0..15`); **16 ô mới (`16..31`) sẽ mãi mãi rỗng**, bảng mới cấp phát thừa bộ nhớ nhưng độ dài các ô cũ không giảm đi chút nào.

## 8. Bộ dữ liệu thử

| Trường hợp | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| Hai mã hoán vị chữ số | `_index("TX1001")` và `_index("TX1010")` trên bảng 16 ô | Hai chỉ số khác nhau (`4` và `2`) | `4` và `2` |
| Mã có chỉ số > 8 trên bảng 16 ô | `_index("TX1009")` trên `DriverTable(16)` | `12` (`>= 8`, `< 16`) | `12` |
| Mã không có trong bảng | `table.get("TX9999", "không có")` | `"không có"` | `"không có"` |
| Cập nhật tên mã đã có | `put("TX1001", "An")`, `put("TX1001", "An (ca tối)")` | `get("TX1001") == "An (ca tối)"`, `_size` không tăng | Đạt như mong đợi |
