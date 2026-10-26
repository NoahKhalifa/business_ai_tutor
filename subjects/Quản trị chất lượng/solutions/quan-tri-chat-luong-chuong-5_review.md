---
reviewed_file: "quan-tri-chat-luong-chuong-5_solution.md"
reviewed_at: "2026-10-26T00:00:00+07:00"
review_round: 2
overall_score: 7.0
verdict: "REVISE"
criteria:
  correctness: 9
  logic: 3
  calculation: 10
  vn_context: 8
  pedagogy: 3
---

# Báo cáo rà soát: Trắc nghiệm Chương 5

## Kết luận

**Tổng: 7,0/10 — Verdict: REVISE.** Bộ đáp án 23 câu phù hợp với `Text.md`, nhưng cách trả lời không đạt hard gate MCQ. Review vòng 1 đã PASS sai vì chỉ dựa vào danh sách pattern cấm của script, không phát hiện cụm boilerplate tùy biến.

## Audit summary

- questions: 23
- answers: 23
- option_lines: A=23, B=23, C=23, D=23
- cite_lines: 69
- note_lines: 23
- banned_patterns trong script: 0
- custom boilerplate: 69 lần câu “Nội dung này thuộc khía cạnh khác...”
- unique_notes: 2/23
- verdict thủ công: REVISE

## Đối chiếu đáp án

| Nhóm câu | Đáp án | Kết quả |
|---|---|---|
| 1–6 | B, B, D, B, B, B | Khớp cam kết lãnh đạo TQM, 7 nguyên tắc ISO 9000:2015, cơ cấu Giải thưởng Chất lượng trong giáo trình, ISO 26000 và nguyên lý hướng khách hàng. |
| 7–12 | B, A, D, A, D, C | Khớp 10 điều khoản ISO 9001:2015, nguyên lý TQM, 5S, tính tự nguyện của ISO 9000 và ISO 22000. |
| 13–18 | A, B, A, C, A, C | Khớp định nghĩa TQM của ISO, ISO 14000, triết lý ISO 9000, hai xu hướng QTCL và bước đầu triển khai TQM. |
| 19–23 | B, C, B, D, A | Khớp SA8000, nguyên tắc lãnh đạo, 7 tiêu chí giải thưởng, mục tiêu TQM và quan hệ nhân quả quản lý–sản phẩm. |

## Phát hiện cần sửa

1. Mỗi câu có ba phương án sai dùng cùng một lý do, nên không phân biệt được các tiêu chuẩn/khái niệm.
2. 21/23 lưu ý trùng nhau; không đáp ứng yêu cầu lưu ý riêng theo câu.
3. Các câu phủ định 2, 6, 8, 10 và 15 cần ghi rõ “chọn/không chọn” thay vì dùng dấu đúng/sai mơ hồ.
4. Câu 3 đúng theo giáo trình tại `Text.md` dòng 4375–4392; khi rewrite phải giữ ghi chú rằng tên/cơ cấu giải thưởng đang theo tài liệu môn học.

## Hành động

Rewrite 23 câu theo MCQ compact, giữ bảng đáp án hiện tại, viết lý do riêng cho A/B/C/D và lưu ý riêng cho từng câu; sau đó audit và review lại.
