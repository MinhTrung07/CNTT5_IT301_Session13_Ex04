# Phân tích lỗi: bảng tài xế tự mở rộng

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
|---|---:|---:|---:|---|
| 1. `put("TX1001", "Tài xế 1")` | 1 | 8 | 0 | Không (`1 // 8 = 0 < 0.75`) |
| 2. `put("TX1002", "Tài xế 2")` | 2 | 8 | 0 | Không (`2 // 8 = 0 < 0.75`) |
| 3. `put("TX1003", "Tài xế 3")` | 3 | 8 | 0 | Không (`3 // 8 = 0 < 0.75`) |
| 4. `put("TX1004", "Tài xế 4")` | 4 | 8 | 0 | Không (`4 // 8 = 0 < 0.75`) |
| 5. `put("TX1005", "Tài xế 5")` | 5 | 8 | 0 | Không (`5 // 8 = 0 < 0.75`) |
| 6. `put("TX1006", "Tài xế 6")` | 6 | 8 | 0 | Không (`6 // 8 = 0 < 0.75`) |
| 7. `put("TX1007", "Tài xế 7")` | 7 | 8 | 0 | Không (`7 // 8 = 0 < 0.75`) |
| 8. `put("TX1008", "Tài xế 8")` | 24 | 32 | 0 | **Có (2 lần lồng nhau)**: `8 // 8 = 1 >= 0.75` gọi `_resize()` (`8 -> 16`), bên trong chèn lại 8 cặp làm `_size` lên `16`, `16 // 16 = 1 >= 0.75` gọi tiếp `_resize()` (`16 -> 32`), chèn lại 8 cặp làm `_size` lên `24`, cuối cùng `24 // 32 = 0` |
| 9. `put("TX1009", "Tài xế 9")` | 25 | 32 | 0 | Không (`25 // 32 = 0 < 0.75`) |
| 10. `put("TX1010", "Tài xế 10")` | 26 | 32 | 0 | Không (`26 // 32 = 0 < 0.75`) |
| 11. `put("TX1011", "Tài xế 11")` | 27 | 32 | 0 | Không (`27 // 32 = 0 < 0.75`) |
| 12. `put("TX1012", "Tài xế 12")` | 28 | 32 | 0 | Không (`28 // 32 = 0 < 0.75`) |
| 13. `put("TX1013", "Tài xế 13")` | 29 | 32 | 0 | Không (`29 // 32 = 0 < 0.75`) |

## 2. Phép chia trong load_factor và lần mở rộng đầu

- Trong mã hiện tại, `load_factor()` viết `return self._size // self._capacity`. Toán tử `//` là **chia lấy phần nguyên**:
  - Khi `_size < _capacity`, thương luôn là `0` (ví dụ `6 // 8 = 0`, `7 // 8 = 0`).
  - Khi `_size == _capacity`, thương mới nhảy lên `1` (`8 // 8 = 1`), và lập tức kích hoạt `_resize()` tăng gấp đôi `_capacity` nên `_size` lại nhỏ hơn `_capacity` (không bao giờ đạt `2`). Vì vậy trên kịch bản này `load_factor()` chỉ nhận đúng hai giá trị `0` hoặc `1`.
- Với điều kiện `>= 0.75`, bảng chỉ mở rộng khi `load_factor()` đạt `1`, tức là ở **tài xế thứ 8** (`TX1008`) — chậm hơn 1 bước so với đặc tả (tài xế thứ 7).

## 3. put bên trong _resize

- Trước khi vào vòng lặp băm lại, `_resize()` tạo bảng mới hoàn toàn rỗng (`self._buckets = [[] for _ in range(self._capacity)]`) nhưng **không đặt lại `_size`** và lại gọi `self.put(pair[0], pair[1])`.
- Vì bảng mới chưa có khóa nào, mỗi lần `self.put(...)` coi đó là khóa mới và cộng thêm `1` vào `self._size` (tức đếm trùng toàn bộ các cặp đang được di chuyển).
- Sau lần mở rộng ở tài xế thứ 8 (`TX1008`), `_size` nhảy lên **24** (gấp 3 lần số tài xế thực tế là 8) do chuỗi gọi lồng nhau sau:

```text
put("TX1008", "Tài xế 8")
  -> thêm vào bảng 8 ô, _size = 8, load_factor() = 8 // 8 = 1 >= 0.75
  -> gọi _resize() lần 1: _capacity = 16, tạo 16 ô rỗng
       -> lặp 8 cặp cũ, gọi self.put(...) từng cặp:
            cặp 1..7: _size tăng 9 -> 15 (15 // 16 = 0)
            cặp thứ 8: _size = 16, load_factor() = 16 // 16 = 1 >= 0.75
            -> gọi _resize() lần 2 (lồng bên trong): _capacity = 32, tạo 32 ô rỗng
                 -> lặp 8 cặp đang có trong bảng 16 ô, gọi self.put(...) từng cặp:
                      cặp 1..8: _size tăng 17 -> 24 (24 // 32 = 0 < 0.75, không gọi thêm)
            <- kết thúc _resize() lần 2
  <- kết thúc _resize() lần 1 (kết quả: _capacity = 32, _size = 24)
```

## 4. Chỉ sửa phép chia thì còn lỗi gì

Nếu chỉ đổi `//` thành `/` trong `load_factor()` nhưng giữ nguyên `>= 0.75` và giữ `_resize()` gọi `self.put(...)`, chạy kịch bản cho kết quả:

```text
Sau  6 tài xế: 32 ô, size 18, hệ số tải 0.5625
Sau  7 tài xế: 32 ô, size 19, hệ số tải 0.59375
Sau 13 tài xế: 64 ô, size 37, hệ số tải 0.578125
Tra đúng: 13/13
```

Hai lỗi vẫn còn tồn tại:
1. **`_resize()` gọi `put()`** làm `_size` bị cộng dồn sai (sau 6 tài xế báo `18`, sau 13 tài xế báo `37`) và kích hoạt mở rộng lồng nhau (`8 -> 16 -> 32` ngay ở tài xế thứ 6, rồi `32 -> 64` ở tài xế thứ 12).
2. **Điều kiện `>= 0.75`** làm bảng mở rộng ngay tại tài xế thứ 6 (`6 / 8 = 0.75`), trái với đặc tả "lớn hơn 0,75" (phải chờ tới tài xế thứ 7).

## 5. > 0.75 hay >= 0.75

- Với `>= 0.75`, bảng 8 ô mở rộng ở **tài xế thứ 6** (`6 / 8 = 0.75`). Với `> 0.75` theo đúng đặc tả, bảng 8 ô giữ nguyên ở tài xế thứ 6 và chỉ mở rộng ở **tài xế thứ 7** (`7 / 8 = 0.875`).
- Chạy thử với **1.000 tài xế** (đã sửa đúng `load_factor` và `_resize`):
  - Điều kiện `> 0.75`: mở rộng 8 lần tại các mốc `7, 13, 25, 49, 97, 193, 385, 769` → số ô cuối cùng là **2.048**.
  - Điều kiện `>= 0.75`: mở rộng 8 lần tại các mốc `6, 12, 24, 48, 96, 192, 384, 768` → số ô cuối cùng cũng là **2.048**.
- Hai điều kiện cho **cùng số ô cuối cùng (2.048)** khi nhập 1.000 tài xế vì 1.000 nằm hẳn giữa hai ngưỡng `769` và `1.536`. Tuy nhiên, nếu số tài xế rơi đúng các mốc ranh giới `6, 12, 24, 48, 96, 192, 384, 768`, dùng `>=` sẽ cấp số ô gấp đôi so với `>`.

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

Sau khi sửa đúng đặc tả (`> 0.75`), khi thêm lần lượt 100 tài xế:

| Lần mở rộng | Xảy ra ở tài xế thứ | Chuyển dung lượng | Số cặp được băm lại |
|---:|---:|---|---:|
| 1 | 7 | 8 → 16 | 7 |
| 2 | 13 | 16 → 32 | 13 |
| 3 | 25 | 32 → 64 | 25 |
| 4 | 49 | 64 → 128 | 49 |
| 5 | 97 | 128 → 256 | 97 |

- Tổng số lần mở rộng: **5 lần** (bảng cuối cùng có **256 ô**).
- Tổng số cặp được băm lại: `7 + 13 + 25 + 49 + 97 = 191` cặp.

## 7. Gấp đôi hay cộng thêm 8 ô

Khi nhập **1.000 tài xế** (ngưỡng `load_factor() > 0.75`, bắt đầu từ 8 ô):
- **Gấp đôi số ô (`capacity *= 2`):**
  - Chỉ mở rộng **8 lần** (từ 8 lên 2.048 ô).
  - Tổng số cặp băm lại là `7 + 13 + 25 + 49 + 97 + 193 + 385 + 769 = 1.538` cặp (~`1,5n`, tức tổng chi phí O(n) → trung bình khấu hao **O(1)** cho mỗi lệnh `put`).
- **Cộng thêm 8 ô cố định (`capacity += 8`):**
  - Phải mở rộng tới **166 lần** (từ 8 lên `8 + 166 × 8 = 1.336` ô, vì `1.000 / 0.75 ≈ 1.333,3`).
  - Tổng số cặp băm lại là **83.332** cặp (tăng theo cấp số cộng → tổng chi phí bậc **O(n²)**, trung bình **O(n)** mỗi lệnh `put`).
- Do đó phải gấp đôi dung lượng để giữ thời gian thêm phần tử ổn định O(1) khấu hao khi dữ liệu mở rộng lên hàng chục nghìn tài xế.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Thêm 6 tài xế (`TX1001`..`TX1006`) | `_capacity = 8`, `size() = 6`, `load_factor() = 0.75` (chưa mở rộng) | Đạt: `8 ô, size 6, load_factor 0.75` |
| Thêm 7 tài xế (`TX1001`..`TX1007`) | `_capacity = 16`, `len(_buckets) = 16`, `size() = 7`, `load_factor() = 0.4375` | Đạt: `16 ô, size 7, load_factor 0.4375` |
| Có sẵn 6 tài xế, gọi `put("TX1001", "mới")` lặp 20 lần | Không đổi `_capacity = 8`, `size() = 6`, `get("TX1001") == "mới"` | Đạt: `8 ô, size 6`, tên cập nhật đúng `"mới"` |
| Thêm 100 tài xế (`TX1001`..`TX1100`) | `_capacity = 256`, `size() = 100`, tra đúng 100/100, mọi cặp nằm đúng ô `_index(key)` | Đạt: `256 ô, size 100`, 100/100 cặp đúng vị trí |
| Tra mã không tồn tại (`get("TX9999")` và `get("TX9999", "N/A")`) | Trả `None` (mặc định) và `"N/A"` khi truyền `default` | Đạt: trả đúng `None` và `"N/A"` |
