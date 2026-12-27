# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | `criterion` (`"1"`, `"2"` hoặc `"3"`) | Danh sách 6 suất xếp theo tiêu chí đã chọn (`show_rows`), giữ nguyên `shows` gốc | Tiêu chí khác `1, 2, 3` -> `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| 2. Đặt vé | `code` (str), `seats_text` (str số nguyên) | `Đã đặt vé suất <MÃ>, còn <n> ghế` | Không có mã -> `Lỗi: Không có suất <MÃ>`<br>Hết vé (`0` ghế) -> `Lỗi: Suất <MÃ> đã hết vé`<br>Số vé không hợp lệ hoặc vượt ghế trống -> `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. Xem suất còn vé | Không nhập thêm | Các suất có `ghế trống > 0` xếp theo tiêu chí 1 | Không còn suất nào -> `Tất cả các suất đã hết vé.` |
| 4. Thoát | Chọn `4` (str) | `Tạm biệt!` và dừng | Chọn ngoài `1-4` -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `shows = make_shows()`.
2. Lặp vô hạn: gọi `show_menu()` và đọc lựa chọn `choice`.
3. Xử lý theo `choice`:
   - `1`: in menu phụ 3 tiêu chí, đọc `criterion`, gọi `sort_shows(shows, criterion)` và in qua `show_rows(...)`.
   - `2`: nhập `code` và `seats_text`, gọi `book(shows, code, seats_text)`, in số ghế còn lại.
   - `3`: gọi `still_open(shows)` và in các suất còn ghế qua `show_rows(...)`.
   - `4`: in `Tạm biệt!` và thoát vòng lặp.
   - Khác `1-4`: báo lựa chọn không hợp lệ.
4. Bắt `ValueError` ở ngoài khối điều hướng để in `Lỗi: <thông báo>` mà chương trình vẫn chạy tiếp.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- **Khóa tuple của từng tiêu chí** (với mỗi suất `s = [mã, phim, giờ, phòng, ghế trống]`):
  - Tiêu chí 1 (giờ tăng, phòng tăng): `(s[2], s[3])`
  - Tiêu chí 2 (ghế giảm, giờ tăng, phòng tăng): `(-s[4], s[2], s[3])`
  - Tiêu chí 3 (tên phim A-Z, giờ tăng): `(s[1], s[2])`
- **Cách Python so sánh hai tuple:** so từng cặp phần tử từ trái sang phải; phần tử nào nhỏ hơn thì tuple đó đứng trước. Nếu phần tử ở vị trí đầu bằng nhau thì mới xét tiếp phần tử kế sau.

### Chạy tay tiêu chí 2 trên 6 suất mẫu
Khóa `(-s[4], s[2], s[3])` của từng suất:
- `S01` (`19:30`, `P3`, `42`): `(-42, "19:30", 3)`
- `S02` (`09:15`, `P1`, `120`): `(-120, "09:15", 1)`
- `S03` (`09:15`, `P2`, `42`): `(-42, "09:15", 2)`
- `S04` (`21:50`, `P1`, `0`): `(0, "21:50", 1)`
- `S05` (`14:00`, `P2`, `80`): `(-80, "14:00", 2)`
- `S06` (`19:30`, `P1`, `42`): `(-42, "19:30", 1)`

Thứ tự tăng dần theo khóa tuple (tức kết quả hiển thị):
1. `S02` `(-120, "09:15", 1)`
2. `S05` `(-80, "14:00", 2)`
3. `S03` `(-42, "09:15", 2)`
4. `S06` `(-42, "19:30", 1)`
5. `S01` `(-42, "19:30", 3)`
6. `S04` `(0, "21:50", 1)`

## 4. Vì sao reverse=True sai

- Khi dùng khóa `(ghế trống, giờ, phòng)` kèm `reverse=True`, Python đảo ngược chiều của **cả ba** thành phần trong tuple: ghế giảm dần (đúng), nhưng giờ và phòng cũng bị xếp **giảm dần** (sai).
- Cụ thể với nhóm cùng `42` ghế trống (`S01`, `S03`, `S06`):
  - Kết quả sai khi bật `reverse=True`: `S01 (19:30, P3)` → `S06 (19:30, P1)` → `S03 (09:15, P2)` (giờ muộn và phòng lớn lại lên trước).
  - Dùng `(-s[4], s[2], s[3])` không có `reverse` chỉ đổi dấu số ghế, nên nhóm `42` ghế ra đúng `S03 (09:15, P2)` → `S06 (19:30, P1)` → `S01 (19:30, P3)`.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp `sort_shows`:** thời gian $O(n \log n)$ và bộ nhớ phụ $O(n)$ (Timsort tạo list kết quả mới và vùng nhớ tạm khi trộn).
- **`sorted(shows, ...)` vs `shows.sort(...)`:**
  - `sorted(...)` tạo và trả về một **list mới** đã sắp xếp, giúp `shows` gốc giữ nguyên thứ tự lên lịch.
  - `list.sort()` sắp xếp **tại chỗ** trực tiếp trên list gốc nên làm mất thứ tự ban đầu, đồng thời luôn trả về `None`.
