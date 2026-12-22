# Trả lời câu hỏi

## 1. Khi chưa đặt thứ tự lớp cho `.overlay`, chuột phải vào tên phòng khám ở đầu trang, chọn Kiểm tra, phần tử được chọn là gì và vì sao?

- **Phần tử được chọn:** `<p class="site-name">Nha khoa Răng Xinh</p>` (nằm trong `<header>`).
- **Vì sao:** Trong `css/style.css`, phần đầu trang `header` có `position: sticky; top: 0; z-index: 10;` nên tạo ra một **ngữ cảnh xếp chồng** với thứ tự lớp là **`10`**. Khi `.overlay` có `position: fixed;` nhưng **chưa đặt `z-index`** (mặc định là `auto`, tương đương lớp `0`), lớp `10` của `header` vẫn lớn hơn lớp `0` của `.overlay`. Vì vậy `header` nằm đè lên trên lớp phủ tối, và khi chuột phải vào tên phòng khám để Kiểm tra, trình duyệt chọn thẳng thẻ `.site-name` bên trong `header` thay vì `.overlay`.

## 2. Điểm tựa của nút "Đóng" là gì nếu bỏ `position` của `.dialog`?

- **Điểm tựa của nút "Đóng" (`.close-link`):** chính là phần tử **`.overlay`** (tổ tiên gần nhất có `position` khác `static`).
- **Giải thích:** `.close-link` đang có `position: absolute; top: 0.75rem; right: 0.75rem;`. Theo quy tắc của `position: absolute`, trình duyệt sẽ tìm **tổ tiên gần nhất có `position` khác `static`** để làm điểm tựa tính tọa độ:
  1. Nếu bỏ `position: relative;` ở `.dialog`, `.dialog` trở về mặc định `static` nên trình duyệt bỏ qua `.dialog`.
  2. Tổ tiên ngay phía trên `.dialog` là `<div class="overlay">`, đang có `position: fixed;` (khác `static`).
  3. Do đó, `.overlay` trở thành điểm tựa, khiến nút **"Đóng"** bị đẩy ra **góc trên bên phải của cả màn hình / lớp phủ**, cách mép trên và mép phải khung nhìn `0.75rem` (`12 px`), chứ không còn nằm ở góc trên bên phải của hộp trắng `.dialog` nữa.
