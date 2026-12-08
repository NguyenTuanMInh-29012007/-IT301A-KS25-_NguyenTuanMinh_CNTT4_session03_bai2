# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 |không |Danh sách các đơn hàng |Không |
| 2 |String, Interger |Thêm sách thành công |Mã trống, mã đã có, tên trống: đúng thông báo trong docstring của `add_book` |
| 3 |String, Interger |trừ tồn và in số cuốn còn lại |**Số lượng, giá bán sai.** `0`, `-2`, `2.5`, `abc`, bỏ trống: in `Lỗi: Số lượng phải là số nguyên dương` (hoặc `Giá bán phải là số nguyên dương`), kho giữ nguyên, Mã không có: `Lỗi: Mã sách <MÃ> không có trong kho`. Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn`, tồn giữ nguyên. Bán đúng bằng số tồn thì còn 0 cuốn |
| 4 |Không |danh sách top 3 sách tồn nhiều nhất |Không |
| Menu |Interger | In `Đã đóng sổ kho. Hẹn gặp lại!` |**Lựa chọn menu không hợp lệ.** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình
- Tạo kho `books = make_books()`, rồi lặp mãi: hiển thị Menu, người dùng chọn chức năng:
    + 1. Xem kho sách: duyệt qua toàn bộ kho và in mỗi đầu sách một dòng kèm số thứ tự, rồi dòng `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>`. Kho rỗng thì in `Kho sách đang trống`
    + 2. Nhập sách: nhập mã (bỏ khoảng trắng hai đầu, không phân biệt hoa thường), dùng `find_book` để rẽ nhánh:
        - Mã đã có: in `Mã đã có: <tên> (tồn <n>).`, hỏi số lượng nhập thêm, cộng dồn bằng `add_stock` và in `Đã cộng thêm sách. Tồn mới: <n>`
        - Mã mới: hỏi tên, giá bán, số lượng, thêm vào cuối kho bằng `add_book` và in `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.`
        - Dữ liệu sai (mã trống, tên trống, giá hoặc số lượng không phải số nguyên dương): in `Lỗi: <thông báo>`, kho giữ nguyên
    + 3. Bán sách: nhập mã và số lượng bán, dùng `sell_book` để trừ tồn và in số cuốn còn lại. Mã không có, số lượng sai hoặc bán quá tồn: in `Lỗi: <thông báo>`, tồn giữ nguyên
    + 4. Top 3 sách tồn nhiều nhất: dùng `top_stock(books, 3)` để lấy 3 đầu sách tồn nhiều nhất (bằng nhau giữ thứ tự kho), in `Top 3 sách tồn nhiều nhất:` rồi từng dòng kèm số thứ tự. Thứ tự của kho không đổi
    + 5. Thoát: người dùng chọn 5 -> in `Đã đóng sổ kho. Hẹn gặp lại!` và dừng
    + Lựa chọn khác 1-5: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
- Không sắp xếp thẳng trên `books` (như `books.sort()`) vì sẽ đổi thứ tự kho, làm sai số thứ tự ở chức năng 1; đề yêu cầu thứ tự kho không đổi
- Dùng `sorted(...)` tạo list mới rồi lấy 3 phần tử đầu. `sorted` ổn định nên tồn bằng nhau giữ thứ tự kho
- Bộ nhớ phụ: **O(n)** (list mới chứa n tham chiếu)

## 4. Big-O

n là số đầu sách trong kho.

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho | O(n) | Duyệt n đầu sách một lần để in và cộng dồn số cuốn, giá trị tồn |
| 2. Nhập sách | O(n) | `find_book` tìm tuần tự O(n); cộng dồn (`add_stock`) hoặc `append` (`add_book`) là O(1). Nhánh mã mới còn kiểm tra trùng mã, cũng là O(n) |
| 3. Bán sách | O(n) | `find_book` tìm tuần tự O(n); kiểm tra số lượng và trừ tồn là O(1) |
| 4. Top 3 | O(n log n) | `sorted` tốn O(n log n) rồi cắt 3 phần tử đầu là O(1) |
