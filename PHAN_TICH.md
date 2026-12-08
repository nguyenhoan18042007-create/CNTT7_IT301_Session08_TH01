# Hàng chờ nhận hàng Viettel Post

| Lệnh | Đầu vào | Kết quả |
|---|---|---|
| 1 | Không | In chuỗi từ head đến None và số khách đang chờ. Hàng rỗng in None và 0 khách. |
| 2 | Không | Tăng issued, nối số mới vào cuối, báo mã và số người phía trước. |
| 3 | Không | Lấy khách đầu và mời tới quầy. Khi rỗng in “Không còn khách trong hàng chờ.” |
| 4 | Mã VP và ba chữ số | Trả vị trí từ 1 và số khách phía trước bằng vị trí trừ 1. |
| 5 | Mã khách | Xóa lần xuất hiện đầu tiên và báo khách đã rời hàng. |
| 6 | Không | In lời chào và thoát. |

Luồng xử lý: khởi tạo bốn khách một lần, in menu, đọc lựa chọn, gọi nghiệp vụ, in kết quả rồi quay lại menu. Lệnh 4–5 bỏ khoảng trắng ở hai đầu và viết hoa mã. Mã sai dạng báo “Lỗi: Số thứ tự phải có dạng VP và 3 chữ số”. Mã hợp lệ nhưng vắng mặt báo “Lỗi: Không có số <mã> trong hàng chờ”. Menu sai yêu cầu nhập lại từ 1 đến 6.

## Theo dõi liên kết
Các số dưới đây lược bỏ tiền tố VP. Mũi tên biểu diễn next. Trong mỗi hàng, head trỏ tới phần tử đầu và tail trỏ tới phần tử cuối.
~~~
Ban đầu        001 → 002 → 003 → 004 → None
Gọi 001              002 → 003 → 004 → None
Cấp 005              002 → 003 → 004 → 005 → None
Tra 003              002 → 003 → 004 → 005 → None  (vị trí 2)
005 bỏ về            002 → 003 → 004 → None
Cấp tiếp             002 → 003 → 004 → 006 → None
~~~
Khi 005 rời hàng, đặt 004.next = None và tail = 004. Biến issued vẫn bằng 5 nên lần cấp sau tạo 006.

| Trạng thái | remove_first | remove(x) |
|---|---|---|
| Rỗng | IndexError(EMPTY_MESSAGE) | False |
| Chỉ có A | Trả A, đặt hai đầu về None | Xóa A cho cùng trạng thái và trả True. Mã khác trả False. |
| A → B → C | Trả A, head = B | Xóa A dời head sang B. Xóa B nối A với C. Xóa C đặt tail = B và B.next = None. |
| Mã vắng mặt | Luôn lấy đầu nếu có | False, giữ nguyên hàng |

add_last, remove_first, take_ticket và call_next mất O(1). count và to_text duyệt đủ n nút. find, position, remove và leave mất O(n) trong trường hợp xấu nhất. Các thao tác trên nút dùng O(1) bộ nhớ phụ, riêng xuất chuỗi cần O(n). Menu cấp số còn gọi count để báo số khách phía trước nên cả chức năng này mất O(n).
