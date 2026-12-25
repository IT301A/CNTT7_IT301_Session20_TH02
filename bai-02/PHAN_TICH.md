# Phân tích và thiết kế: lịch khám Tâm Anh

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch khám | Lựa chọn `"1"` (`str`) | Các dòng `<vị trí>. <bác sĩ> \| <giờ> \| <bệnh nhân>` từ 0 | Không sửa lịch gốc |
| 2. Tra lượt khám của bác sĩ | `doctor` (`str`) | Các dòng giữ vị trí + `<BS>: <k> lượt khám, từ vị trí <i> đến <j>` | - Chưa có lịch: `<BS>: chưa có lượt khám (vị trí chèn <i>)`<br>- Sai mã: `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số` |
| 3. Thêm lượt khám | `doctor`, `time_text`, `patient` (`str`) | `Đã thêm <BS> lúc <HH:MM> ở vị trí <i>` | - Sai mã BS: `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số`<br>- Sai giờ: `Lỗi: Giờ khám phải có dạng HH:MM từ 07:00 đến 17:00`<br>- Sai mã BN: `Lỗi: Mã bệnh nhân phải có dạng BN và 4 chữ số`<br>- Trùng giờ: `Lỗi: Bác sĩ <BS> đã có lịch lúc <HH:MM>` |
| 4. Thoát | Lựa chọn `"4"` (`str`) | `Lịch có <n> lượt khám. Tạm biệt!` và thoát | - Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `visits = make_visits()`.
2. Vào vòng lặp `while True`:
   - Gọi `show_menu()`, đọc `choice` (`strip()`).
   - `"1"`: gọi `show_rows(visits, 0)`.
   - `"2"`: chuẩn hóa mã bác sĩ bằng `check_doctor`, gọi `visits_of(visits, doc)`; nếu rỗng in thông báo vị trí chèn, nếu có thì in các dòng và khoảng `[start, end]`.
   - `"3"`: kiểm tra/chèn bằng `add_visit` (có `try/except ValueError`), in xác nhận hoặc `Lỗi: <err>`.
   - `"4"`: in tổng số lượt và thoát.
   - Khác: in thông báo lựa chọn không hợp lệ.

## 3. first_position và after_last: giải thuật, chạy tay

- Cả hai đều dùng tìm kiếm nhị phân trên nửa khoảng `[lo, hi)` với `lo = 0, hi = len(visits)`.
- **Điểm khác nhau duy nhất:**
  - `first_position`: thu hẹp bên phải khi `visits[mid][0] >= target` (điều kiện dịch `lo = mid + 1` là `visits[mid][0] < target`).
  - `after_last`: thu hẹp bên phải khi `visits[mid][0] > target` (điều kiện dịch `lo = mid + 1` là `visits[mid][0] <= target`).
- Chạy tay trên dữ liệu mẫu (8 phần tử):
  - `BS104`: `first_position = 2`, `after_last = 5` (3 lượt: vị trí 2, 3, 4).
  - `BS105`: `first_position = 5`, `after_last = 5` (0 lượt, vị trí chèn 5).

## 4. So với cách "gặp là dừng rồi đi hai phía"

- Cách "gặp là dừng rồi đi hai phía" dễ sót biên khi cài đặt lùi/tiến, và với bác sĩ có $k$ lượt nằm rải rác hoặc nhiều bản ghi thì thao tác dò hai đầu kém tường minh hơn.
- Hai lần tìm kiếm nhị phân xác định trực tiếp đoạn `[first_position, after_last)` trong $O(\log n)$ phép so sánh.

## 5. Thêm lượt khám và Big-O

- `add_visit` dùng `first_position` và `after_last` để khoanh đoạn của bác sĩ, rồi tìm kiếm nhị phân theo giờ trong đoạn đó để kiểm tra trùng giờ và tìm vị trí chèn `lo`, sau đó `visits.insert(lo, ...)`.
- **Tra cứu (`first_position`, `after_last`, `visits_of`):** Thời gian $O(\log n + k)$ (trong đó $k$ là số lượt của bác sĩ để copy lát cắt), bộ nhớ phụ $O(k)$ cho list kết quả mới.
- **Thêm (`add_visit`):** Tìm vị trí $O(\log n)$; dịch chuyển phần tử khi `insert` tốn $O(n)$ trong trường hợp xấu nhất.