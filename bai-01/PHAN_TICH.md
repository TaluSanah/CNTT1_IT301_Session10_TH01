# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

Hàm nghiệp vụ nhận dữ liệu qua tham số, không gọi input() hay print(); main.py xử lý giao tiếp.

| Chức năng | Input | Output | Trường hợp lỗi |
|---|---|---|---|
| Xem tin nhắn | Không có | In nội dung; nếu rỗng là (trống) | Không đổi lịch sử. |
| Thêm một từ | Chuỗi 1–20 ký tự, không khoảng trắng | Thêm từ và in tin nhắn mới | Sai dữ liệu: Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự. |
| Xóa từ cuối | Không có | Trả từ bị xóa, in tin nhắn mới | Rỗng: Lỗi: Tin nhắn đang trống. |
| Hoàn tác | Không có | Đảo thao tác gần nhất, in kết quả | Hết lịch sử: Lỗi: Không có thao tác để hoàn tác. |
| Làm lại | Không có | Thực hiện lại thao tác vừa hoàn tác, in kết quả | Hết lịch sử: Lỗi: Không có thao tác để làm lại. |
| Thoát | Chọn 6 | Đã lưu bản nháp. Tạm biệt! | Lựa chọn sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6. |

Thêm hoặc xóa từ mới sẽ xóa lịch sử làm lại. pop/peek trên ArrayStack rỗng báo IndexError("ngăn xếp rỗng").

## 2. Luồng chương trình

1. Khởi tạo nội dung Chào anh Hùng và lưu ba từ ban đầu vào lịch sử hoàn tác.
2. Lặp menu để xem, thêm từ, xóa, hoàn tác hoặc làm lại.
3. Thao tác mới cập nhật tin nhắn, lưu vào ngăn xếp hoàn tác và xóa ngăn xếp làm lại.
4. Hoàn tác đảo thao tác gần nhất rồi chuyển nó sang ngăn xếp làm lại; làm lại thực hiện lại thao tác rồi chuyển về ngăn xếp hoàn tác.
5. Báo lỗi nhưng tiếp tục menu; chỉ lựa chọn thoát mới kết thúc chương trình.

## 3. Hai ngăn xếp sau từng thao tác của màn hình mẫu

Trong bảng, “thêm từ” là thao tác đưa một từ vào cuối tin nhắn. Ngăn xếp ghi từ đáy đến đỉnh; phần tử bên phải là đỉnh.

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác | Ngăn xếp làm lại |
|---|---|---|---|
| Bắt đầu | Chào anh Hùng | [(thêm, Chào), (thêm, anh), (thêm, Hùng)] | [] |
| Xem | Chào anh Hùng | [(thêm, Chào), (thêm, anh), (thêm, Hùng)] | [] |
| Xóa Hùng | Chào anh | [thêm Chào, thêm anh, thêm Hùng, xóa Hùng] | [] |
| Thêm Lan | Chào anh Lan | [thêm Chào, thêm anh, thêm Hùng, xóa Hùng, thêm Lan] | [] |
| Hoàn tác thêm Lan | Chào anh | [thêm Chào, thêm anh, thêm Hùng, xóa Hùng] | [thêm Lan] |
| Hoàn tác xóa Hùng | Chào anh Hùng | [thêm Chào, thêm anh, thêm Hùng] | [thêm Lan, xóa Hùng] |
| Làm lại xóa Hùng | Chào anh | [thêm Chào, thêm anh, thêm Hùng, xóa Hùng] | [thêm Lan] |

Thêm hoặc xóa từ mới sau khi hoàn tác tạo nhánh lịch sử mới nên ngăn xếp làm lại bị xóa.

## 4. Vì sao đỉnh ngăn xếp ở cuối list?

Đỉnh ở cuối giúp push bằng append() và pop() đều O(1) trung bình; peek bằng chỉ số cuối cũng O(1). Nếu đặt đỉnh ở đầu, insert(0, ...) và pop(0) phải dịch chuyển phần tử nên tốn O(n).
