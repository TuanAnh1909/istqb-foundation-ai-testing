# ShopMini – Đặc tả app giả định

ShopMini là một web bán hàng nhỏ, **không có thật**, dùng làm đối tượng test (test object) cho mọi bài tập và lab.
Các user story được viết có chủ đích: có phần rõ ràng để luyện kỹ thuật, và có **một số chỗ mơ hồ hoặc thiếu** để luyện static testing (Chương 3). Đừng sửa file này khi tìm thấy lỗi; ghi lại trong bài tập.

## US-01 Đăng ký tài khoản
*Là khách, tôi muốn đăng ký tài khoản để mua hàng.*

Acceptance criteria:
1. Email bắt buộc, đúng định dạng, chưa tồn tại trong hệ thống.
2. Tuổi là số nguyên từ 18 đến 60 (bao gồm cả 18 và 60).
3. Mật khẩu dài 8 đến 20 ký tự, có ít nhất 1 chữ hoa và 1 chữ số.
4. Đăng ký thành công thì hiện thông báo "Đăng ký thành công" và chuyển tới trang đăng nhập.
5. Mỗi trường sai hiện thông báo lỗi ngay dưới trường đó.

## US-02 Đăng nhập và khóa tài khoản
*Là thành viên, tôi muốn đăng nhập an toàn.*

Acceptance criteria:
1. Đăng nhập đúng email + mật khẩu thì vào trang chủ.
2. Sai mật khẩu 3 lần liên tiếp thì tài khoản bị khóa 15 phút.
3. Đăng nhập đúng trước khi bị khóa thì bộ đếm số lần sai trở về 0.
4. Trong thời gian bị khóa, mọi lần đăng nhập đều bị từ chối, kể cả đúng mật khẩu.
5. Hết 15 phút, tài khoản tự mở khóa.

## US-03 Phí vận chuyển và giảm giá
*Là người mua, tôi muốn biết phí ship và giảm giá trước khi thanh toán.*

Quy tắc:
1. Đơn hàng từ 500.000đ trở lên được miễn phí ship. Dưới mức đó phí ship là 30.000đ.
2. Thành viên VIP được giảm 10% giá trị đơn hàng.
3. Mã giảm giá hợp lệ giảm 50.000đ.
4. Thành viên VIP được miễn phí ship với mọi đơn.
5. Giảm giá được áp dụng trước khi tính phí ship.

## US-04 Trạng thái đơn hàng
*Là người mua, tôi muốn theo dõi đơn hàng.*

Trạng thái: `Mới` → `Đã thanh toán` → `Đang giao` → `Đã giao`.
1. Đơn `Mới` có thể thanh toán hoặc hủy.
2. Đơn `Đã thanh toán` có thể chuyển sang `Đang giao` hoặc hủy (hoàn tiền).
3. Đơn `Đang giao` không thể hủy.
4. Đơn `Đã giao` có thể yêu cầu trả hàng trong 7 ngày.
5. Đơn `Mới` không thanh toán sau 24 giờ thì tự hủy.

## US-05 Giỏ hàng
*Là người mua, tôi muốn thêm sản phẩm vào giỏ.*

1. Mỗi sản phẩm được đặt số lượng từ 1 đến 10.
2. Giỏ hàng chứa tối đa 20 sản phẩm.
3. Khi hết hàng, nút "Thêm vào giỏ" bị vô hiệu hóa.
4. Tổng tiền cập nhật ngay khi đổi số lượng.
