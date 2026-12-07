# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
 1 | string | Từng đơn kèm số thứ tự, sau đó in `Tổng: <số đơn> đơn, thu hộ <tổng tiền>.` | Không có |
 2 | string | `Đã thêm đơn <mã>. Hiện có <n> đơn.` | `add_order` raise `ValueError` mã trống, mã đã tồn tại , người nhận trống, quận trống, tiền thu hộ không phải số nguyên không âm  |
 3 | string | Thông tin đơn tìm thấy kèm số lần so sánh mã  | `Không tìm thấy đơn <mã>` kèm số lần so sánh bằng số đơn hiện có  |
 4 | string | `Quận <tên> có <k> đơn.` | Không có (nếu quận không có đơn nào hoặc gõ khác kiểu chữ hoa/thường vẫn đếm đúng `<k>`) |
 5 | string | `Đã lưu ca làm việc. Tạm biệt!` và thoát vòng lặp | Không có |
 Menu | Lựa chọn menu (`str` nhập từ `input()`) | In menu 5 chức năng và thực thi chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (khi nhập `abc`, `7`, `2.5`, số âm hoặc bấm Enter để trống) và in lại menu, chương trình không dừng |

## 2. Luồng chương trình

 Lặp vô hạn :
    In menu gồm 5 chức năng và nhận chuỗi lựa chọn từ bàn phím.
    Nếu lựa chọn không phải số nguyên hợp lệ từ `1` đến `5`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.
   Nếu chọn 1: duyệt từng đơn kèm số thứ tự để in và cộng dồn tiền thu hộ, cuối cùng in `Tổng: <số đơn> đơn, thu hộ <tổng tiền>.`.
    Nếu chọn 2: nhập mã đơn, người nhận, quận, tiền thu hộ; chuyển kiểu tiền thu hộ nếu đúng số nguyên, . Nếu hợp lệ thì thêm vào cuối danh sách và in `Đã thêm đơn <mã>. Hiện có <n> đơn.`; nếu có `ValueError` thì bắt lỗi, in `Lỗi: <thông báo>` và giữ nguyên danh sách.
    Nếu chọn 3: nhập mã đơn, tìm kiếm tuyến tính từ đầu danh sách và dừng ngay khi khớp, đếm số lần so sánh mã; in đơn tìm thấy hoặc `Không tìm thấy đơn <mã>` kèm số lần so sánh.
    Nếu chọn 4: nhập tên quận, đếm số đơn khớp quận (không phân biệt hoa/thường) và in `Quận <tên> có <k> đơn.`.
    Nếu chọn 5: in `Đã lưu ca làm việc. Tạm biệt!` và thoát khỏi vòng lặp kết thúc chương trình.
## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu |1 lần  |1 lần  |
| Mã ở cuối |5 lần  |n lần  |
| Mã không có |5 lần |n lần  |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|1 |O(n) mỗi lần hiện thị cần duyệt qua toàn bộ mảng để hiển thị | |
|1 |O(n) |mỗi lần thêm cần kiểm tra xem có mã đơn đó hay không để thêm dữ liệu mới |
|1 |O(n) |mỗi lần kiểm tra cứu duyệt qua toàn bôj mảng để kiểm tra xem mã  có tồn tại trong mảng hay không  |
|1 |O(n) |Mỗi lần kiểm tra cần duyệt mảng từ đầu tới cuối rồi cộng dồn vào biến đếm sau đó hiển thị |
