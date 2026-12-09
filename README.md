# ISTQB Foundation + AI Testing

Project học toàn bộ **ISTQB Certified Tester Foundation Level (CTFL) v4.0.1**, rồi áp dụng tư duy test để **viết test case cùng Claude** và tự động hóa bằng **Playwright**.

## Mục tiêu
1. **2 tuần đầu:** nắm đủ kiến thức Foundation để áp dụng ngay vào dự án thật.
2. **Đến tháng 3/2027:** ôn sâu, làm đề thi thử và thi chứng chỉ CTFL.
3. Dùng các kỹ thuật test (EP, BVA, Decision Table, State Transition, ATDD…) để viết test case với Claude, và biết cách *kiểm thử lại chính output của AI*.

## Bắt đầu từ đâu
1. Đọc [LO-TRINH.md](LO-TRINH.md) để biết hôm nay học gì.
2. Học theo từng chương trong [`chapters/`](chapters): `notes.md` → `exercises.md` → `quiz.md`.
3. Tick tiến độ trong [progress.md](progress.md) (64 learning objectives).
4. Tra thuật ngữ trong [`glossary/`](glossary).
5. Thực hành trên app giả định [ShopMini](sample-app/requirements.md).
6. Áp dụng với AI trong [`ai-testcase-lab/`](ai-testcase-lab).

## Cấu trúc
```
├── LO-TRINH.md            # Lộ trình 2 tuần + ôn thi đến tháng 3
├── progress.md            # Checklist 64 LO (K1/K2/K3)
├── glossary/              # Thuật ngữ Anh–Việt theo chương
├── chapters/              # 6 chương: notes, exercises, quiz
├── sample-app/            # Đặc tả app giả định ShopMini (đối tượng test)
├── ai-testcase-lab/       # Viết test case với Claude: prompt, template, lab, review
└── mock-exams/            # Đề thi thử
```

## Quy ước
- Ghi chú bằng tiếng Việt, giữ nguyên thuật ngữ tiếng Anh như trong đề thi.
- Nguồn chính: ISTQB CTFL Syllabus v4.0.1. Syllabus không được chép vào repo; tải bản gốc tại [istqb.org](https://www.istqb.org/).
