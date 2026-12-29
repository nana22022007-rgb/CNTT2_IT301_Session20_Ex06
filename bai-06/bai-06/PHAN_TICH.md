# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem bưu gửi trong kho** | Không cần nhập thêm | Từng dòng `<vị trí>. <số hiệu>` bắt đầu từ `0` theo thứ tự tăng dần (`Kho hiện đang trống.` nếu kho rỗng) | - **Bẫy 3**: phản ánh đúng đồng bộ `codes` và `code_set`. |
| **2. Nhận bưu gửi** | `text` (`str`): số hiệu dạng `EE` + `9` chữ số + `VN` (không phân biệt hoa/thường) | Chèn vào `codes` tại vị trí giữ thứ tự tăng dần và thêm vào `code_set`; in:<br>`Đã nhận <số hiệu> ở vị trí <i>` | - **Bẫy 1, 2** (nhỏ hơn mọi số hiệu -> vị trí `0`; lớn hơn mọi số hiệu -> `len(codes)`): chèn đúng, không `IndexError`.<br>- **Bẫy 3** (trùng số hiệu hoặc sai định dạng): giữ nguyên cả `codes` và `code_set`.<br>- Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`<br>- Đã có: `Lỗi: Số hiệu đã có: <số hiệu>` |
| **3. Phát xong bưu gửi** | `text` (`str`): số hiệu dạng `EE` + `9` chữ số + `VN` | Xóa khỏi cả `codes` và `code_set`; in:<br>`Đã phát <số hiệu>` | - **Bẫy 1** (`bisect_left` trả vị trí chèn khi không có): kiểm tra `idx >= len(codes) or codes[idx] != code` để báo lỗi.<br>- **Bẫy 3**: giữ nguyên kho khi lỗi.<br>- Không tồn tại: `Lỗi: Không có số hiệu: <số hiệu>`<br>- Sai định dạng: `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN` |
| **4. Kiểm tra hàng loạt** | `text` (`str`): nhiều số hiệu cách nhau bởi dấu phẩy hoặc khoảng trắng | Dùng `has_list` kiểm tra từng số hiệu; in:<br>`Có <k>/<n> số hiệu trong kho`<br>Nếu thiếu, in thêm `Không có: <danh sách>` | - **Bẫy 4** (chuỗi rỗng / chỉ có dấu phẩy và khoảng trắng): `Lỗi: Chưa nhập số hiệu nào`<br>- **Bẫy 4** (có ít nhất 1 số hiệu sai định dạng): báo lỗi cho cả lượt `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`<br>- **Bẫy 5**: `has_list` chạy `O(log n)`, 60.000 lần tra trên 300.000 số hiệu < 2 giây. |
| **5. Đo so sánh list và set** | Không cần nhập thêm (`n = 100.000, 200.000, 400.000`, `20.000` lần tra) | Bảng 5 cột `n \| list nhị phân (ms) \| set (ms) \| list (KB) \| set (KB)` | Thực thi an toàn bằng `timeit` và `sys.getsizeof`. |
| **6. Thoát** | `choice = "6"` | `Kho còn <số lượng> bưu gửi. Tạm biệt!` và kết thúc chương trình | Không có |
| **Menu chính** | `choice` (`str` `"1"`–`"6"`) | Điều hướng tới chức năng tương ứng | Nhập ngoài `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `tracker = Tracker(make_codes())` với 8 số hiệu mẫu đã sắp tăng dần trong `codes` và `code_set`.
2. Lặp vô hạn (`while True`):
   - In menu chính (6 chức năng) và đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - `choice == "1"`: duyệt `enumerate(tracker.codes)` in `<i >. <code >`.
   - `choice == "2"`: nhập chuỗi số hiệu -> gọi `tracker.add(text)` trong khối `try/except ValueError` -> thành công in `Đã nhận <code> ở vị trí <idx>`, lỗi in `Lỗi: <error>`.
   - `choice == "3"`: nhập chuỗi số hiệu -> gọi `tracker.deliver(text)` trong `try/except ValueError` -> thành công in `Đã phát <code>`, lỗi in `Lỗi: <error>`.
   - `choice == "4"`: nhập danh sách số hiệu -> gọi `tracker.batch(text)` trong `try/except ValueError` -> in `Có <k>/<n> số hiệu trong kho` và dòng `Không có: ...` (nếu có số hiệu thiếu).
   - `choice == "5"`: gọi `benchmark()` và in bảng so sánh thời gian + bộ nhớ.
   - `choice == "6"`: in `Kho còn <len(tracker.codes)> bưu gửi. Tạm biệt!` và thoát (`break`).
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` và lặp lại.

## 3. `has_list` và `deliver`: giải thuật, chạy tay

### Giải thuật `has_list(self, code)`
1. Dùng `idx = bisect_left(self.codes, code)` để tìm bằng tìm kiếm nhị phân vị trí đầu tiên có phần tử `>= code` (độ phức tạp `O(log n)`).
2. Kiểm tra điều kiện biên: `idx < len(self.codes)` (tránh `IndexError` khi `code` lớn hơn mọi phần tử) **và** `self.codes[idx] == code` (vì `bisect_left` trả về vị trí chèn ngay cả khi `code` không tồn tại).
3. Trả về `True` nếu thỏa cả hai điều kiện, ngược lại `False`.

### Giải thuật `deliver(self, text)`
1. Chuẩn hóa và kiểm tra định dạng qua `code = check_code(text)`. Nếu sai định dạng, ném `ValueError("Số hiệu phải có dạng EE, 9 chữ số, VN")` trước khi đụng vào kho.
2. Tìm vị trí bằng `idx = bisect_left(self.codes, code)`.
3. Nếu `idx >= len(self.codes)` hoặc `self.codes[idx] != code`: ném `ValueError(f"Không có số hiệu: {code}")`, giữ nguyên `codes` và `code_set`.
4. Xóa đồng thời ở cả hai cấu trúc: `self.codes.pop(idx)` và `self.code_set.remove(code)`, rồi trả về `code`.

### Chạy tay trên `make_codes()` (8 phần tử, chỉ số `0..7`)
Danh sách `codes`:
`[0:"EE100200301VN", 1:"EE100200315VN", 2:"EE100200342VN", 3:"EE100200388VN", 4:"EE100200410VN", 5:"EE100200457VN", 6:"EE100200493VN", 7:"EE100200520VN"]`

- **Trường hợp 1 — Số hiệu CÓ trong kho (`"EE100200388VN"`):**
  - `has_list("EE100200388VN")`:
    - `bisect_left` thu hẹp đoạn `[0, 8)`: `mid=4` (`410 > 388`) -> `high=4`; `mid=2` (`342 < 388`) -> `low=3`; `mid=3` (`388 == 388`) -> `high=3`. Kết thúc trả `idx = 3`.
    - Kiểm tra `3 < 8` (Đúng) và `codes[3] == "EE100200388VN"` (Đúng) -> trả về **`True`**.
  - `deliver("EE100200388VN")`:
    - `check_code` trả về `"EE100200388VN"`.
    - `bisect_left` trả `idx = 3`. Điều kiện `3 >= 8 or codes[3] != ...` là Sai (tìm thấy).
    - `codes.pop(3)` xóa `"EE100200388VN"` (còn 7 phần tử), `code_set.remove("EE100200388VN")` -> trả về `"EE100200388VN"`, hai cấu trúc khớp nhau.

- **Trường hợp 2 — Số hiệu LỚN HƠN MỌI SỐ HIỆU trong kho (`"EE100200999VN"`):**
  - `has_list("EE100200999VN")`:
    - `bisect_left` thu hẹp đoạn `[0, 8)`: `mid=4` (`410 < 999`) -> `low=5`; `mid=6` (`493 < 999`) -> `low=7`; `mid=7` (`520 < 999`) -> `low=8`. Kết thúc trả `idx = 8` (`== len(codes)`).
    - Kiểm tra `8 < 8` (Sai) -> dừng ngắn mạch, không truy cập `codes[8]`, không `IndexError`, trả về **`False`**.
  - `deliver("EE100200999VN")`:
    - `check_code` trả về `"EE100200999VN"`.
    - `bisect_left` trả `idx = 8`. Điều kiện `8 >= 8` là Đúng -> ném `ValueError("Không có số hiệu: EE100200999VN")`, `codes` và `code_set` giữ nguyên.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: `Python 3.14.6 | Windows 11 (AMD64)`

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---|---|---|---|---|
| 100.000 | 20.7 | 3.2 | 781 | 4096 |
| 200.000 | 21.3 | 4.1 | 1563 | 8192 |
| 400.000 | 27.6 | 4.0 | 3125 | 16384 |

### Bảng so sánh Big-O (giữa `list` xếp sẵn và `set`)

| Thao tác | `list` xếp sẵn (`codes`) | `set` (`code_set`) |
|---|---|---|
| **Tra cứu (`has_list` / `has_set`)** | `O(log n)` | `O(1)` trung bình |
| **Nhận (`add`: chèn)** | `O(n)` (tìm vị trí `O(log n)` + `insert` dịch phần tử `O(n)`) | `O(1)` trung bình |
| **Phát xong (`deliver`: xóa)** | `O(n)` (tìm vị trí `O(log n)` + `pop` dịch phần tử `O(n)`) | `O(1)` trung bình |

## 5. Chọn list hay set

- **Khi nào nên chọn `list` xếp sẵn dù tra chậm hơn `set`:**
  1. **Cần in / xuất danh sách theo thứ tự tăng dần:** `list` đã xếp sẵn cho phép duyệt in trực tiếp `O(n)` không cần gọi `sorted()` lại mỗi lần xem kho.
  2. **Cần tìm theo khoảng hoặc số hiệu kế tiếp/lân cận:** nhờ `bisect_left`, có thể tìm nhanh mọi số hiệu nằm trong dải `[EE100200300VN .. EE100200500VN]` hoặc tìm mã gần nhất, điều mà `set` (bảng băm) không hỗ trợ trực tiếp.
  3. **Tiết kiệm bộ nhớ RAM:** theo số đo thực tế, `list` chỉ tốn khoảng **1/5** dung lượng cấu trúc bảng ngoài so với `set` (`3.125 KB` so với `16.384 KB` ở `n = 400.000`), vì bảng băm của `set` luôn phải chừa nhiều ô trống để giảm đụng độ.
- **Đề xuất cho bưu cục VNPost:**
  - Nếu bưu cục quy mô vừa/nhỏ (vài nghìn đến vài chục nghìn bưu gửi) hoặc thiết bị đầu cuối ít RAM và thường xuyên cần in danh sách sắp xếp theo mã / tra dải mã: dùng **`list` xếp sẵn + `bisect_left`** (20.000 lần tra trên 400.000 mã chỉ mất `27.6 ms`, hoàn toàn dư sức cho tác nghiệp).
  - Nếu là **kho trung tâm / tổng kho** có hàng trăm nghìn đến hàng triệu bưu gửi, tần suất **nhận (`add`) và phát (`deliver`) liên tục** ở mức cao (nơi `list.insert`/`pop` tốn `O(n)` gây nghẽn): nên dùng **`set`** (đạt `O(1)` cho cả tra, thêm, xóa) và chỉ sắp xếp khi cần xuất báo cáo cuối ca.
