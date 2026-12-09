# AI Test Case Lab – viết test case cùng Claude

Ý tưởng chính: **Claude là một "junior tester" rất nhanh, còn bạn là test lead review.** Output của AI cũng là một work product, nên phải được test như mọi work product khác (Chương 3: static testing).

## Quy trình 5 bước cho mỗi lab
1. **Tự làm trước** bằng tay theo kỹ thuật (bài tập chương 4 / 5). Không bỏ bước này: đây là "expected result" để so sánh.
2. **Prompt Claude** bằng template trong [`prompts/`](prompts): requirement + kỹ thuật bắt buộc + format test case + yêu cầu truy vết về AC.
3. **So sánh** output với bản tự làm, lưu output vào `outputs/lab-XX-<ngày>.md`.
4. **Đo** và ghi vào `reviews/lab-XX.md` theo [template review](templates/review.md):
   - Coverage đạt được (partition, boundary, cột decision table, transition).
   - Test thiếu, test thừa/trùng.
   - "Hallucination": test cho hành vi không có trong requirement.
   - Expected result mơ hồ hoặc sai.
   - Câu hỏi làm rõ mà Claude *nên* hỏi nhưng không hỏi.
5. **Cải tiến prompt**, chạy lại, ghi lại bài học (giống retrospective, FL-2.1.6).

## Danh sách lab
| Lab | Kỹ thuật | Đối tượng | Prompt |
|---|---|---|---|
| [01](labs/lab-01-ep-bva.md) | EP + BVA | US-01 Đăng ký, US-05 Giỏ hàng | [ep-bva](prompts/01-ep-bva.md) |
| [02](labs/lab-02-decision-table.md) | Decision Table | US-03 Phí ship / giảm giá | [decision-table](prompts/02-decision-table.md) |
| [03](labs/lab-03-state-transition.md) | State Transition | US-02 Khóa tài khoản, US-04 Đơn hàng | [state-transition](prompts/03-state-transition.md) |
| [04](labs/lab-04-atdd.md) | ATDD | US-05 Giỏ hàng | [atdd](prompts/04-atdd.md) |
| [05](labs/lab-05-review-requirement.md) | Static testing | Toàn bộ đặc tả ShopMini | [review](prompts/05-review-requirement.md) |
| [06](labs/lab-06-risk-priority.md) | Risk-based prioritization | Bộ test từ lab 1–4 | [risk](prompts/06-risk-priority.md) |
| 07 (tháng 1) | Automation | Playwright cho ShopMini | sẽ bổ sung |

## Lab 07 – Playwright (giai đoạn 2)
ShopMini là app giả định nên chưa có gì để chạy. Kế hoạch: dựng một bản HTML/JS tĩnh tối giản của ShopMini (có cài vài bug cố ý), rồi chuyển các test case đã review ở lab 1–4 thành Playwright test. Phần này sẽ thêm sau khi xong 2 tuần đầu.
