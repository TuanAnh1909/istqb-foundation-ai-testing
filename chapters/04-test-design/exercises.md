# Bài tập Chương 4

Dùng [ShopMini](../../sample-app/requirements.md). Mỗi bài: ghi rõ coverage items, test cases, và % coverage đạt được. Giữ lại bài làm tay để so sánh với Claude ở [AI Lab](../../ai-testcase-lab).

**4.1 Equivalence Partitioning (FL-4.2.1, K3).** US-01: xác định partition hợp lệ/không hợp lệ cho email, tuổi, mật khẩu. Viết số test tối thiểu đạt 100% EP coverage (each choice).

**4.2 Boundary Value Analysis (FL-4.2.2, K3).** Tuổi (18–60), độ dài mật khẩu (8–20), số lượng sản phẩm (1–10). Làm cả **2-value** và **3-value BVA**, so sánh số test.

**4.3 Decision Table (FL-4.2.3, K3).** US-03: điều kiện VIP / đơn ≥ 500k / có mã giảm giá. Lập bảng đầy đủ, rút gọn, ghi các cột không khả thi hoặc mơ hồ (liên hệ bài 3.1).

**4.4 State Transition (FL-4.2.4, K3).** US-02 (khóa tài khoản) và US-04 (đơn hàng): vẽ sơ đồ trạng thái, lập bảng trạng thái, viết test đạt *all states*, *valid transitions* (0-switch), và tìm *invalid transitions*.

**4.5 White-box (FL-4.3.1–4.3.3).** Với đoạn pseudo-code tính phí ship bạn tự viết cho US-03, tính statement coverage và branch coverage của bộ test ở bài 4.3.

**4.6 Experience-based (FL-4.4.x).** Viết danh sách error guessing cho form đăng ký (≥ 10 mục), 1 test charter khám phá cho giỏ hàng (60 phút), và 1 checklist cho trang thanh toán.

**4.7 ATDD (FL-4.5.1–4.5.3, K3).** Viết lại AC của US-05 theo dạng scenario (Given/When/Then) và rule-oriented, rồi suy ra test case theo ATDD.
