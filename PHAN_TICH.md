# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Xem hàng chờ |Xem hàng chờ |Danh sách cuộc gọi và số cuộc gọi đang chờ |Không có cuộc gọi đang chờ |
|Có cuộc gọi đến |Số điện thoại (str) |Đã xếp cuộc gọi mới vào hàng chờ |Số điện thoại sai định dạng hoặc số đang trong hàng chờ |
|Nhận cuộc gọi |Lựa chọn (str) |Nhận cuộc gọi đầu tiên trong hàng |Không có cuộc gọi đang chờ |
|Xem cuộc gọi tiếp theo |Lựa chọn (str) |Hiển thị cuộc gọi đầu hàng |Không có cuộc gọi đang chờ |
|Thoát |Lựa chọn (str) |Kết thúc chương trình |Không có |
|Nhập sai lựa chọn |Lựa chọn (str) |Không có |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình
- Tạo hàng chờ ban đầu gồm 3 cuộc gọi
- Hiển thị menu và nhận lựa chọn từ người dùng
- Nếu chọn 1 thì duyệt hàng chờ và in các cuộc gọi
- Nếu chọn 2 thì kiểm tra số điện thoại, nếu hợp lệ thì thêm vào cuối hàng
- Nếu chọn 3 thì lấy cuộc gọi ở đầu hàng để xử lý
- Nếu chọn 4 thì xem cuộc gọi đầu hàng nhưng không xóa
- Nếu chọn 5 thì kết thúc chương trình
- Nếu nhập sai thì thông báo lỗi và quay lại menu

## 3. Sơ đồ head, tail
Ban đầu: head -> CG001 -> CG002 -> CG003 -> None, tail -> CG003
Thêm CG004: head -> CG001 -> CG002 -> CG003 -> CG004 -> None, tail -> CG004
Nhận CG001: head -> CG002 -> CG003 -> CG004 -> None, tail -> CG004
Hàng chờ rỗng: head = None, tail = None

## 4. Big-O và so với list
enqueue(): O(1), thêm vào cuối hàng
dequeue(): O(1), lấy phần tử đầu hàng
peek(): O(1), xem phần tử đầu hàng
is_empty(): O(1), kiểm tra hàng có rỗng không
size(): O(1), lấy số phần tử

- So với List
Thêm cuối list: O(1) trung bình
Xóa đầu list: O(n) vì phải dịch chuyển phần tử
LinkedQueue lấy đầu hàng nhanh hơn vì không cần dịch chuyển các node