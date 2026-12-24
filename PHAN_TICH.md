# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa | Gọi dịch vụ? | `_cache` sau lần hỏi |
| :--- | :--- | :--- | :--- |
| 1. `quote(5.2, "Bike")` | `5` | Có (`calls = 1`) | `{5: 35400}` |
| 2. `quote(5.2, "Car")` | `5` | Không (`calls = 1`) | `{5: 35400}` |
| 3. `quote(5.8, "Bike")` | `5` | Không (`calls = 1`) | `{5: 35400}` |
| 4. `quote(5.24, "Bike")` | `5` | Không (`calls = 1`) | `{5: 35400}` |

## 2. Khóa thiếu loại xe; vì sao không dùng `list`
- Mã cũ dùng `key = int(distance_km)`, nên thiếu **loại xe (`vehicle`)** và mất phần thập phân. Vì vậy `Car 5.2 km` bị khớp nhầm với `Bike 5.2 km` đang có trong `_cache`.
- Không dùng `list` như `[distance_km, vehicle]` làm khóa vì `list` không hashable (`TypeError: unhashable type: 'list'`). Khóa ghép phải dùng `tuple` `(dist, vehicle)`.

## 3. `int` hay `round`
- `5.2`: `int` -> `5`, `round(x, 1)` -> `5.2`
- `5.24`: `int` -> `5`, `round(x, 1)` -> `5.2`
- `5.8`: `int` -> `5`, `round(x, 1)` -> `5.8`
- `5.25`: `int` -> `5`, `round(x, 1)` -> `5.2` (round-half-to-even của Python; lưu ý sai số biểu diễn `float`).
- Trùng khóa: `int` gộp cả 4 về `5`; `round(x, 1)` gộp `5.2`, `5.24`, `5.25` về `5.2`, còn `5.8` tách riêng.

## 4. Gọi dịch vụ với quãng đường nào
- Theo đặc tả, cần gọi `self._service.price(dist, vehicle)` với `dist = round(distance_km, 1)`. Nếu gọi với quãng đường gốc, giá lưu theo khóa `(dist, vehicle)` sẽ phụ thuộc vào **thứ tự/lần hỏi đầu tiên** (độ lệch do số thực gốc).
- Ví dụ hai thứ tự: gọi `quote(5.24, "Bike")` trước rồi `quote(5.2, "Bike")` sau, so với gọi `quote(5.2, "Bike")` trước.

## 5. `clear` và `clear()`
- `self._cache.clear` chỉ tham chiếu tới bound method mà không gọi hàm nên không xóa gì, Python vẫn coi là biểu thức hợp lệ nên không báo lỗi.
- Sửa thành `self._cache.clear()`.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm
- Kịch bản có `1 + 1 + 1 + 1 + 1000 + 1 = 1005` lần gọi `quote`.
- Sau khi sửa: gọi dịch vụ **4 lần** (3 lần trước `reset`, 1 lần sau `reset`).
- Không có cache: **1005 lần**.
- Tiết kiệm: `1001` lần; ở mức `300 ms`/lần tương đương `300.300 ms` (~300,3 giây).

## 7. Kích thước bộ nhớ đệm
- Không phình vô hạn nếu miền quãng đường bị giới hạn và có `reset()` khi đổi `surge`.
- Quãng đường `0.1` đến `50 km` (bước `0.1`, ~500 mức) × 2 loại xe -> tối đa khoảng **1.000 khóa**.
- Không đáng dùng khi tỷ lệ lặp lại quá thấp, dữ liệu đổi liên tục khó kiểm soát invalidation, hoặc bộ nhớ quá hạn chế.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| :--- | :--- | :--- |
| `(5.2, "Bike")` và `(5.2, "Car")` | `35400` và `90700` (2 lần gọi) | Đúng |
| `(5.2, "Bike")` và `(5.24, "Bike")` | Đều `35400` (1 lần gọi) | Đúng |
| Hỏi lại sau `reset()` | `size() == 0`, gọi lại dịch vụ | Đúng |
| Đổi `surge` nhưng không `reset()` | Trả giá `surge` cũ | Đúng |
| 1.000 lần `(5.2, "Car")` | `calls` không tăng thêm | Đúng |