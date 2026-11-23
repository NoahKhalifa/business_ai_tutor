# TODO — Việc dang dở (handoff cho session sau)

> **Single source of truth cho việc CHƯA HOÀN THÀNH trong project.**
> Mọi AI agent (Claude Code, GitHub Copilot, Codex, Cursor, Aider) đọc file này TRƯỚC khi bắt đầu task mới, để biết có việc dang dở nào cần nối tiếp.
>
> ## Quy ước
> - Mỗi mục có ID `[T-YYYYMMDD-NN]`, **Trạng thái** (`pending` / `in-progress` / `blocked`), **Ưu tiên**, **Mô tả ngắn**, **Hành động cụ thể**, **File liên quan**.
> - Khi hoàn thành: chuyển sang section `## ✅ Đã xong` kèm ngày + commit hash (nếu có). Giữ ở đó 30 ngày rồi xóa.
> - Khi không còn relevant: chuyển sang `## ❌ Bỏ qua` kèm lý do.
> - **KHÔNG xóa mục `pending` mà chưa làm.** Nếu không định làm nữa → mark `❌ Bỏ qua` + lý do.
> - Cập nhật `Cập nhật lần cuối:` ở đầu file mỗi khi thay đổi.

**Cập nhật lần cuối:** 2026-11-15 (đã đóng T-20261115-01: Quản trị sản xuất có lecture MD + summary + đề MD; sẵn sàng giải)

---

## 📦 Ưu tiên CAO — Quản trị sản xuất: chưa có đề bài và bài giảng

- **[T-20261115-01]** — ✅ ĐÃ XONG — **Ưu tiên**: CAO
  - **Mô tả**: User yêu cầu giải bài tập môn Quản trị sản xuất, nhưng thư mục môn hiện chỉ có `metadata.yaml` và các file `.gitkeep`; chưa có PDF/MD bài giảng hoặc đề bài.
  - **Hành động cụ thể**:
    1. ✅ Đã có đề bài MD ở `subjects/Quản trị sản xuất/exercises/md/Quản trị sản xuất ( Luyện tập trắc nhiệm).md` (~140 câu × 7 chương).
    2. ✅ Đã convert 2 PDF bài giảng sang MD bằng `tools/pdf_extract`:
       - `lectures/md/TXCEMG4211_QTSX_Baigiangtext.md` (41 trang, 19 cờ OCR)
       - `lectures/md/TXCEMG4211_QTSX_TLTK.md` (1 trang, tài liệu tham khảo)
    3. ✅ Đã tạo summary `lectures/md/TXCEMG4211_QTSX_Baigiangtext_summary.md` (đủ 9 chương, có công thức + định nghĩa + dòng tham chiếu).
    4. ⏳ Bước tiếp theo: chạy pipeline solution → example → extension → review.
  - **File liên quan**:
    - `subjects/Quản trị sản xuất/exercises/md/Quản trị sản xuất ( Luyện tập trắc nhiệm).md`
    - `subjects/Quản trị sản xuất/lectures/md/TXCEMG4211_QTSX_Baigiangtext.md`
    - `subjects/Quản trị sản xuất/lectures/md/TXCEMG4211_QTSX_Baigiangtext_summary.md`

---

## ⚠️ Ưu tiên TRUNG BÌNH — Quản trị thương hiệu 1: xác nhận 2 câu lỗi nguồn

- **[T-20261115-02]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: Hai câu trong ngân hàng trắc nghiệm không có phương án khớp hoàn toàn với giáo trình.
  - **Hành động cụ thể**:
    1. Xin đáp án chính thức của giảng viên cho Chương 3, Câu 6; giáo trình dòng 3020-3025 xếp cả bốn lựa chọn vào hệ thống nhận diện động.
    2. Xin đáp án chính thức của giảng viên cho Chương 4, Câu 14; các lựa chọn 3/4/5/6 không được phần dẫn chiếu Điều 213 trong giáo trình chứng minh.
    3. Khi có đáp án chính thức, cập nhật solution và review tương ứng.
  - **File liên quan**:
    - `subjects/Quản trị thương hiệu 1/solutions/quan-tri-thuong-hieu-1-luyen-tap-trac-nghiem_solution.md`
    - `subjects/Quản trị thương hiệu 1/solutions/quan-tri-thuong-hieu-1-luyen-tap-trac-nghiem_review.md`

---

## ⚠️ Ưu tiên TRUNG BÌNH — Quản trị rủi ro: xác nhận câu phân loại tài sản

- **[T-20261115-03]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: Chương 5, Câu 34 có hai phương án đều không thuộc tài sản cố định hữu hình.
  - **Hành động cụ thể**: Xin đáp án chính thức của giảng viên; sau đó cập nhật solution và review. B là khoản đầu tư tài chính, D là tài sản lưu động.
  - **File liên quan**:
    - `subjects/Quản trị rủi ro/solutions/quan-tri-rui-ro-luyen-tap-trac-nghiem_solution.md`
    - `subjects/Quản trị rủi ro/solutions/quan-tri-rui-ro-luyen-tap-trac-nghiem_review.md`

---

## 🔊 Ưu tiên CAO — Tiếng Anh Thương Mại 1: Unit 2 audio bị upload nhầm

- **[T-20260704-01]** — in-progress — **Ưu tiên**: CAO (Unit 2 vẫn thiếu audio đúng)
  - **Tiến độ**:
    - ✅ Unit 1 listening (Q26-Q45): đã VERIFY với `Unit1.mp3` → transcript ở `exercises/md/Unit1_transcript.md`. 12/20 dự đoán ban đầu SAI, đã sửa.
    - ⚠️ Unit 2 listening (Q26-Q39, Q50-Q55): **VẪN CHƯA VERIFY** — user upload `Unit2.mp3` nhưng file này thực chất chứa audio Unit 3 (verified qua nội dung Mr. Hall beard/glasses, Brian's birthday, Tanya sports camp, Jeff karate — khớp Unit 3, không phải Unit 2 questions về girl fell off bike / policy number / knife location).
    - ✅ Unit 3 listening (Q26-Q45): đã VERIFY dùng `Unit2.mp3` (nội dung Unit 3) → transcript ở `exercises/md/Unit3_transcript.md`. 12/20 dự đoán ban đầu SAI.
    - ✅ Unit 4 listening (Q26-Q45): đã VERIFY với `Unit4.mp3` → transcript ở `exercises/md/Unit4_transcript.md`. 12/20 dự đoán ban đầu SAI.
  - **Việc còn lại**:
    1. User upload lại đúng file audio cho Unit 2 (câu về girl on bike, policy number Z..., knife location, weather sunny/cloudy...).
    2. Sau đó chạy `python tools/transcribe_units.py` cho file đó.
    3. Rewrite listening Unit 2 solution với đáp án verified + trích transcript.
  - **File liên quan**:
    - `subjects/Tiếng anh thương mại 1/solutions/tieng-anh-thuong-mai-1-unit-2_solution.md` (listening chưa verify)
    - `subjects/Tiếng anh thương mại 1/exercises/audio/Unit2.mp3` (upload nhầm)
    - `subjects/Tiếng anh thương mại 1/exercises/audio/Unit3.mp3` (duplicate của Unit2.mp3)
  - **Ghi chú**:
    - File Whisper transcribe (base model) tự động thông qua `tools/transcribe_units.py`; deps: `openai-whisper`, `static-ffmpeg` (đã pip install).
    - Q14 Unit 4 có OCR issue (verb "notice" trong ngoặc nhưng options về "buy"); Q25 Unit 2 và Q24 Unit 3 có OCR issue với "A.broke" — đã giải theo nội dung logic.

---

## 📝 Ưu tiên TRUNG BÌNH — Tiếng Anh Thương Mại 1: chưa có lecture MD

- **[T-20260704-02]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: `subjects/Tiếng anh thương mại 1/lectures/pdf/` và `lectures/md/` đều trống → solution phải dựa trên chuẩn Cambridge Business English chứ không dẫn được `dòng X-Y` bài giảng.
  - **Hành động cụ thể**: Nếu user cung cấp PDF lecture (giáo trình), chạy `pdf-extract-cli` để convert MD, sau đó rewrite solutions với dẫn dòng lecture chuẩn.
  - **File liên quan**: Toàn bộ solution môn Tiếng Anh Thương Mại 1.

---

## 📚 Ưu tiên CAO — Nhóm môn mới: cần OCR/chuẩn hóa trước khi giải

- **[T-20260714-01]** — pending — **Ưu tiên**: CAO
  - **Mô tả**: Review ngày 2026-07-14 cho 5 môn mới cho thấy các file chương dạng text nhìn chung đọc được, nhưng các file image-only chưa đủ tốt để sinh lời giải tin cậy. Không coi việc MD chỉ nhúng các mảnh PNG là OCR sạch.
  - **Hành động cụ thể**:
    1. `Nguyên lý kế toán`: OCR lại cả 7 file bài tập đang có `ocr_needed: true`; mỗi file hiện có 0 câu hỏi dạng text và 479-793 liên kết ảnh. Convert/kiểm tra thêm `lectures/pdf/TXFACC0111_NLKT_Baitapthuchanh_DA.pdf`.
    2. `Văn hóa kinh doanh`: OCR lại `exercises/md/Văn hóa kinh doanh_Bài kiểm tra.md` đang có `ocr_needed: true`.
    3. `Nguyên lý thống kê`: OCR lại `exercises/md/Nguyên lý thống kê_Bài kiểm tra.md` đang có `ocr_needed: true`.
    4. `Nguyên lý thống kê`: kiểm tra lại công thức bị thiếu ở Chương 4, Câu 29, phương án C; MD hiện chỉ có ảnh công thức cho A, B và D.
    5. ✅ `Kinh tế thương mại đại cương`: đã có lecture MD và summary rồi, không còn là việc mở.
    6. Xác minh các cờ `[VERIFY_OCR]` với PDF gốc trước khi dùng làm dẫn chứng: 54 cờ trong exercise MD dạng text và 852 cờ trong 5 lecture MD. Ưu tiên toàn bộ cờ ở exercise và các đoạn lecture thực sự được trích trong solution; sửa nội dung sai và bỏ cờ sau khi đã xác minh.
  - **File liên quan**:
    - `subjects/Nguyên lý kế toán/exercises/md/*.md`
    - `subjects/Nguyên lý kế toán/lectures/pdf/TXFACC0111_NLKT_Baitapthuchanh_DA.pdf`
    - `subjects/Văn hóa kinh doanh/exercises/md/Văn hóa kinh doanh_Bài kiểm tra.md`
    - `subjects/Nguyên lý thống kê/exercises/md/Nguyên lý thống kê_Bài kiểm tra.md`
    - `subjects/Kinh tế thương mại đại cương/lectures/pdf/Kinh tế thương mai đại cương.pdf`

## 📝 Ưu tiên TRUNG BÌNH — Nhóm môn mới: còn thiếu review và cleanup boilerplate

- **[T-20260714-02]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: Audit lại ngày 2026-07-20 cho thấy pipeline của 5 môn mới đã đi được một đoạn khá xa: `Kinh tế thương mại đại cương` đã đủ solution/review/extension và sạch issue; `Nguyên lý kế toán`, `Nguyên lý thống kê`, `Văn hóa kinh doanh` còn thiếu review; `Quản trị nhân lực căn bản` có đủ solution/review/extension nhưng solution vẫn còn boilerplate nặng.
  - **Hành động cụ thể**:
    1. `Nguyên lý kế toán`: chạy review độc lập cho 7 chương; ưu tiên sửa Ch1 vì check-project đang flag boilerplate trong lời giải.
    2. `Nguyên lý thống kê`: chạy review độc lập cho 6 chương; ưu tiên Ch4 vì đang bị flag boilerplate.
    3. `Văn hóa kinh doanh`: review 5 file solution hiện có, sau đó cleanup boilerplate toàn bộ.
    4. `Quản trị nhân lực căn bản`: rút gọn/cắt boilerplate trong 7 file solution, rồi review lại nếu sửa đáng kể.
    5. Sprint 15 phút ngày 2026-07-20: đã cleanup phần mở đầu của `Nguyên lý kế toán` Ch1 (câu 1-5) và chuẩn hóa 3 câu vải của `Nguyên lý thống kê` Ch4 (câu 13, 24, 28).
    6. Sprint tiếp theo ngày 2026-07-21: đã cleanup tiếp `Nguyên lý kế toán` Ch1 (câu 6-22), rút gọn diễn đạt và giữ nguyên đáp án.
    7. Sprint cùng ngày: đã cleanup nốt `Nguyên lý kế toán` Ch1 (câu 23-25) để file khép lại đồng nhất hơn.
  8. Sprint ngày 2026-07-21: đã tạo review `Nguyên lý kế toán` Ch1 (PASS) và review `Nguyên lý thống kê` Ch4 (REVISE), làm rõ chỗ còn boilerplate/thiếu lập luận.
  9. Sprint cùng ngày: đã dọn comment nội bộ còn sót ở `Nguyên lý kế toán` Ch1 (câu 11-13) để file sạch hơn.
  10. Sprint cùng ngày: đã tạo review `Văn hóa kinh doanh` Ch1 (REVISE) để chốt nợ review đầu tiên của môn này.
  11. Sprint ngày 2026-07-21: đã rút gọn review `Nguyên lý thống kê` Ch4 và cleanup lời giải Ch4 ở các câu mở đầu + bộ câu vải loại 1; audit hiện chỉ còn 5 file `draft solution without review` trong môn này.
  12. Sprint ngày 2026-07-21: đã rút gọn review `Văn hóa kinh doanh` Ch1 để bớt mẫu hóa và tập trung vào các câu cần viết lại theo bản chất.
  - **File liên quan**:
    - `subjects/Kinh tế thương mại đại cương/`
    - `subjects/Nguyên lý kế toán/`
    - `subjects/Nguyên lý thống kê/`
    - `subjects/Quản trị nhân lực căn bản/`
    - `subjects/Văn hóa kinh doanh/`

## 🧾 Ưu tiên TRUNG BÌNH — Nhóm môn mới: chuẩn hóa metadata/cache

- **[T-20260714-03]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: Front matter và metadata của 5 môn chưa đồng nhất với quy ước canonical, dù các hash đã khai báo hiện đều khớp nguồn.
  - **Hành động cụ thể**:
    1. Chuẩn hóa 14 exercise MD của `Kinh tế thương mại đại cương` và `Quản trị nhân lực căn bản`: hiện dùng `exercise_file` như trường nguồn, thiếu `source_hash` và `subject`; nguồn thực tế là DOCX trong `exercises/pdf/`.
    2. Thống nhất trường `subject` của các MD thành ASCII kebab-case theo naming convention; hiện các file đã có trường này đang dùng tên môn tiếng Việt.
    3. Điền `lectures_order` trong `metadata.yaml` của cả 5 môn; hiện tất cả đều là `[]` dù đã có lecture MD.
    4. Quyết định cách quản lý nguồn DOCX: bổ sung schema `source_file` và hỗ trợ DOCX trong `check-project.ps1`, hoặc chuyển đổi DOCX sang PDF/MD theo pipeline. Không đổi tên hay di chuyển file khi chưa có quyết định của user.
  - **File liên quan**:
    - `subjects/Kinh tế thương mại đại cương/exercises/md/*.md`
    - `subjects/Quản trị nhân lực căn bản/exercises/md/*.md`
    - `subjects/{Nguyên lý kế toán,Kinh tế thương mại đại cương,Nguyên lý thống kê,Quản trị nhân lực căn bản,Văn hóa kinh doanh}/metadata.yaml`

---

## 🔥 Ưu tiên CAO — Sửa đáp án trắc nghiệm SAI (đã verify với bài giảng)

> Tất cả 5 mục dưới đây đã hoàn thành ngày 2026-06-12. Xem chi tiết ở section `✅ Đã xong`.

---

## ⚠️ Ưu tiên TRUNG BÌNH — Xác minh PDF gốc trước khi sửa

> Tất cả mục trong section này đã hoàn thành 2026-06-12. Xem chi tiết ở section `✅ Đã xong`.

---

## 📝 Ưu tiên TRUNG BÌNH — Viết lại lời giải QT Marketing (boilerplate)

> [T-20260611-08] đã hoàn thành 2026-06-28. Xem chi tiết ở section `✅ Đã xong`.

## 📋 Ưu tiên THẤP — Làm lại các file _review.md

> [T-20260611-10] đã hoàn thành 2026-06-13. Xem chi tiết ở section `✅ Đã xong`. Phát hiện thêm 2 nghi vấn mới — xem [T-20260613-01] và [T-20260613-02] dưới đây.

---

## 📝 Ưu tiên TRUNG BÌNH — Rewrite MCQ solutions theo skill mới

> [T-20260613-04] đã hoàn thành 2026-06-14. Xem chi tiết ở section `✅ Đã xong`.

---

---

## 📚 Ưu tiên TRUNG BÌNH — Thêm "Đáp án ôn tập chương" cho các môn còn lại

> [T-20260614-01] đã hoàn thành 2026-06-28. Xem chi tiết ở section `✅ Đã xong`.

---

## 💡 Việc khác — Ý tưởng/đề xuất

- **[T-20260917-01]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: Review vòng 1 file `exam-in-middle-term_solution.md` môn Quản trị chất lượng đạt 6,7/10, verdict REVISE. ✅ Ngày 2026-09-17 đã sửa 4 đáp án sai: Câu 7 thành B, Câu 18 thành D, Câu 27 thành A, Câu 35 thành A; đồng thời sửa giải thích và đặt `review_round: 1`. Phần còn lại là chuẩn hóa cấu trúc: audit MCQ vẫn fail vì file chưa có per-question/per-option, chỉ có 10 cite-line và không có lưu ý riêng.
  - **Hành động cụ thể**:
    1. ✅ Đã sửa bốn đáp án và giải thích tương ứng.
    2. Rewrite 40 câu theo template MCQ compact, có phân tích A/B/C/D, cite-line và lưu ý riêng.
    3. Chạy `scripts/audit-mcq-solutions.py`, sau đó review vòng 2.
    4. ✅ Câu 37 đã chọn **C** khi bắt buộc chọn một phương án, đồng thời giữ cảnh báo rằng cặp chuẩn là “phiếu ghi chép và phiếu xác nhận”.
  - **File liên quan**:
    - `subjects/Quản trị chất lượng/solutions/exam-in-middle-term_solution.md`
    - `subjects/Quản trị chất lượng/solutions/exam-in-middle-term_review.md`
    - `subjects/Quản trị chất lượng/exercises/md/Exam in middle term.md`

- **[T-20260914-01]** — pending — **Ưu tiên**: TRUNG BÌNH
  - **Mô tả**: Khi giải toàn bộ đề `Quản trị chất lượng`, phát hiện 2 câu trắc nghiệm không có đáp án A/B/C/D duy nhất theo bài giảng hiện có. Câu 3 Chương 4 chọn B là đúng. Ngày 2026-10-26 đã rewrite toàn bộ solution Chương 4 theo rule MCQ, xóa 66 dòng loại trừ boilerplate và 22 lưu ý trùng nhau; audit PASS và review vòng 3 đạt 9,2/10 PASS.
  - **Hành động cụ thể**:
    1. Xác minh với PDF/nguồn đề gốc hoặc giảng viên: Chương 4 Câu 20, vì bài giảng phân loại phiếu kiểm tra thành "ghi chép" và "xác nhận" nhưng đề không có phương án ghép đúng cặp này.
    2. Xác minh Chương 7 Câu 5, vì các yếu tố trong cả bốn phương án đều có thể ảnh hưởng tới chương trình/phạm vi đánh giá theo bài giảng.
    3. Nếu nhận được đáp án chính thức, cập nhật `quan-tri-chat-luong-chuong-4_solution.md`, `quan-tri-chat-luong-chuong-7_solution.md` và review tương ứng.
    4. ✅ Đã rewrite `quan-tri-chat-luong-chuong-4_solution.md` theo rule MCQ compact, audit PASS và review vòng 3 PASS. Câu 20 ghi **B*** là phương án gần nhất nếu buộc chọn, nhưng vẫn giữ cặp thuật ngữ chuẩn “ghi chép và xác nhận” trong cảnh báo.
  - **File liên quan**:
    - `subjects/Quản trị chất lượng/solutions/quan-tri-chat-luong-chuong-4_solution.md`
    - `subjects/Quản trị chất lượng/solutions/quan-tri-chat-luong-chuong-7_solution.md`
    - `subjects/Quản trị chất lượng/solutions/quan-tri-chat-luong-chuong-4_review.md`
    - `subjects/Quản trị chất lượng/solutions/quan-tri-chat-luong-chuong-7_review.md`

- **[T-20260914-02]** — pending — **Ưu tiên**: THẤP
  - **Mô tả**: Khi giải đề `Chiến lược kinh doanh quốc tế`, phát hiện Chương 1 Câu 24 hỏi "Trong điều kiện nào doanh nghiệp KHÔNG nên quốc tế hoá?" nhưng cả bốn phương án đều là các lợi thế/điều kiện thuận lợi cho quốc tế hóa.
  - **Hành động cụ thể**:
    1. Xác minh với đề gốc hoặc đáp án chính thức của giảng viên xem câu hỏi có bị thiếu chữ "không" hoặc thiếu phương án phủ định hay không.
    2. Nếu có đáp án chính thức, cập nhật `chien-luoc-kinh-doanh-quoc-te-chuong-1_solution.md`, review chương 1 và file tổng hợp đáp án.
  - **File liên quan**:
    - `subjects/Chiến lược kinh doanh quốc tế/solutions/chien-luoc-kinh-doanh-quoc-te-chuong-1_solution.md`
    - `subjects/Chiến lược kinh doanh quốc tế/solutions/chien-luoc-kinh-doanh-quoc-te-chuong-1_review.md`
    - `subjects/Chiến lược kinh doanh quốc tế/solutions/chien-luoc-kinh-doanh-quoc-te-dap-an-tong-hop.md`

---

## ✅ Đã xong (giữ 30 ngày)

### [T-20261026-01] Quản trị chất lượng: rewrite MCQ Chương 5-8 — *hoàn thành 2026-10-26*
- Đã rewrite cả bốn solution, xóa các câu loại trừ/lưu ý boilerplate và giữ nguyên bộ đáp án đã đối chiếu.
- Chương 5, 6 và 8 audit PASS; review vòng 3 lần lượt đạt 8,7; 8,7; 8,9 và PASS.
- Chương 7 đã rewrite đầy đủ nhưng review vòng 3 vẫn REVISE theo hard gate vì Câu 5 không có đáp án A/B/C/D duy nhất; việc xác minh đáp án chính thức tiếp tục được theo dõi ở `[T-20260914-01]`.
- Đã bổ sung giải thích thứ tự riêng cho các câu quy trình Chương 6, làm rõ Câu 16 Chương 7 và ghi phạm vi “theo bài giảng” cho nội dung pháp lý/cơ quan nhà nước ở Chương 8.
- Detector `check-project.ps1` còn flag Chương 6-8 do nguyên văn các phương án đề lặp cụm dài; review vòng 3 đã xác nhận đây không phải boilerplate của phần lý do.

### [T-20260801-01] Quản trị marketing: siết review gate và rewrite MCQ compact Ch1/Ch2/Ch5 — *hoàn thành 2026-08-01*
- Đã bổ sung hard gate định lượng trong `skills/answer-reviewer/SKILL.md` và script `scripts/audit-mcq-solutions.py`.
- Đã rewrite Ch1, Ch2, Ch5: xóa toàn bộ pattern `Sai. Nhiễu: ...` (105 lần/file), thêm `Lưu ý` cho 35/35 câu mỗi file, giữ đủ đáp án/cite-line.
- Đã cập nhật review Ch1, Ch2, Ch5 sang round 5 PASS với audit summary.
- Verify: `python3 scripts/audit-mcq-solutions.py "subjects/Quản trị marketing/solutions"` báo PASS cho Ch1-Ch5.

### [T-20260714-04] Tạo summary cho lecture MD của 5 môn mới — *hoàn thành 2026-07-20*
- Audit ngày 2026-07-20 cho thấy cả 5 môn mới đều đã có `*_summary.md` trong `lectures/md/`, nên mục pending cũ đã đóng.
- Kết quả hiện tại:
  - `Nguyên lý kế toán`: có `TXFACC0111_NLKT_BGtext_summary.md`
  - `Kinh tế thương mại đại cương`: có `Kinh tế thương mại_Bài giảng_summary.md` và `Kinh tế thương mai đại cương_summary.md`
  - `Nguyên lý thống kê`: có `TXANST0211_NLTK_Baigiangtext_summary.md`
  - `Quản trị nhân lực căn bản`: có `Quản trị nhân lực căn bản_summary.md`
  - `Văn hóa kinh doanh`: có `VHKD_Baigiangtext_summary.md`

### [T-20260614-01] Tạo file `_chapter-review.md` trả lời câu hỏi ôn tập chương trong lecture summary — *hoàn thành 2026-06-28*
- Bối cảnh: ngày 2026-06-14 đã có file mẫu QTCL `subjects/Quản trị chiến lược/lectures/md/quan-tri-chien-luoc_chapter-review.md` (42 câu × 7 chương). Ngày 2026-06-28 đã rà các môn còn lại và chỉ tạo file khi có block câu hỏi ôn tập rõ.
- Đã tạo mới:
  - `subjects/Chủ nghĩa xã hội khoa học/lectures/md/chu-nghia-xa-hoi-khoa-hoc_chapter-review.md` — 37 câu × 7 chương, lấy từ `chu-nghia-xa-hoi-khoa-hoc_summary.md`.
  - `subjects/Tâm lý quản trị kinh doanh/lectures/md/tam-ly-quan-tri-kinh-doanh_chapter-review.md` — 19 câu × 6 chương, lấy từ lecture full `Text.md` vì môn này chưa có summary riêng chứa câu hỏi ôn tập.
- Đã rà và không tạo file mới vì không có block "Câu hỏi ôn tập chương" rõ trong nguồn hiện có:
  - Quản trị marketing: không có lecture summary/chapter-review source trong `lectures/md`.
  - Mua và quản trị nguồn cung: lecture full hiện không có block "Câu hỏi ôn tập chương" tương tự.
  - Quản trị tài chính: `Financial management_summary.md` chỉ có mục "Câu hỏi tự kiểm tra nhanh", chưa phải đáp án ôn tập chương.
  - Khởi sự kinh doanh: `khoi-su-kinh-doanh_summary.md` chỉ có cụm "Năm câu hỏi cốt lõi", chưa phải block ôn tập chương.
  - Tiếng Anh: không thấy nguồn lecture summary/chapter-review phù hợp trong `lectures/md`.
- Verify:
  - `rg -n "^### Câu|^## Chương|total_questions"` xác nhận CNXHKH có 37 câu và Tâm lý QTKD có 19 câu.
  - `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\check-project.ps1 -Subject "Tâm lý quản trị kinh doanh"` báo **Issues: none**.

### [T-20260611-08] Viết lại "Lời giải chi tiết" cho 5 chương QT Marketing — *hoàn thành 2026-06-28*
- Đã rewrite các solution QT Marketing Ch1-Ch5 theo MCQ compact: mỗi câu có đáp án, phân tích A/B/C/D riêng, dẫn dòng bài giảng, lưu ý/sai lầm riêng và ví dụ thực tế phù hợp.
- Tiến độ:
  - Ch5: re-extract PDF gốc, làm sạch đề MD, rewrite solution, cập nhật review round 3.
  - Ch1: re-extract PDF gốc, phục hồi Q3/Q4/Q11, rewrite solution, cập nhật review round 3.
  - Ch2: re-extract PDF gốc, phục hồi Q4/Q11, rewrite solution, cập nhật review round 3.
  - Ch4: re-extract PDF gốc bằng `tools.pdf_extract`, phục hồi Q4/Q11/Q24, làm sạch đề MD, sửa Q3 theo wording PDF, rewrite solution, cập nhật review round 3 PASS.
  - Ch3: rewrite lại ngày 2026-06-28 sau khi phát hiện file solution chỉ còn khung rỗng; cập nhật review round 4 PASS.
- Verify: `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\check-project.ps1 -Subject "Quản trị marketing"` báo **Issues: none**.

### [T-20260611-09] Bổ sung lời giải cho các câu OCR bị ghép — QT Marketing — *hoàn thành 2026-06-28*
- Đã mở/re-extract PDF gốc các chương QT Marketing bị OCR ghép/cắt và cập nhật đề/solution/review tương ứng.
- Tiến độ:
  - Ch5: phục hồi Q4 và Q24 từ PDF extract; đồng thời phát hiện Q3/Q23 trong MD cũ khác PDF và sửa theo PDF gốc.
  - Ch1: phục hồi Q3, Q4, Q11 từ PDF extract và cập nhật đề/solution/review.
  - Ch2: phục hồi Q4, Q11 từ PDF extract và cập nhật đề/solution/review.
  - Ch3: xử lý OCR confusables ở [T-20260613-02].
  - Ch4: phục hồi Q4, Q11, Q24 từ PDF extract ngày 2026-06-28, làm sạch đề, rewrite solution và cập nhật review round 3 PASS.

### [T-20260613-04] Mua & QTNC — Rewrite 6 file solution Ch1-Ch6 theo template MCQ mới — *hoàn thành 2026-06-14*
- Đã rewrite xong toàn bộ 6 file solution Ch1-Ch6 theo template MCQ mới: phân tích riêng A/B/C/D, có dẫn dòng bài giảng, giảm boilerplate, thêm critical engagement khi lecture thiếu/gây nhầm/sai so với chuẩn ngành.
- Tiến độ:
  - Ch1: 30 câu, boilerplate x78 → x5 (~95% giảm). Q3 flag tranh luận đáp án C/B.
  - Ch2: 30 câu, boilerplate = 0. Q21 flag đề kém.
  - Ch3: 30 câu, boilerplate = 0. Giữ Q16/Q17/Q21 đáp án A theo verify T-20260613-01.
  - Ch4: 30 câu; detector còn flag top phrase x6 do cấu trúc "Ghi chú critical engagement" intentional, không phải boilerplate lập luận.
  - Ch5: rewrite 30 câu ngày 2026-06-14, 68 dẫn dòng, không bị `check-project` flag boilerplate.
  - Ch6: rewrite 30 câu ngày 2026-06-14, 44 dẫn dòng, không bị `check-project` flag boilerplate.
- File Ch5/Ch6 đã sửa:
  - `subjects/Mua và quản trị nguồn cung/solutions/mua-va-quan-tri-nguon-cung-luyen-tap-trac-nghiem-chuong-5_solution.md`
  - `subjects/Mua và quản trị nguồn cung/solutions/mua-va-quan-tri-nguon-cung-luyen-tap-trac-nghiem-chuong-6_solution.md`
- Verify: `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\check-project.ps1 -Subject "Mua và quản trị nguồn cung"` hiện chỉ còn 2 flag cũ: Ch1 quote lặp x5 và Ch4 critical engagement x6; Ch5/Ch6 sạch boilerplate.

### [T-20260611-01] Mua & QTNC — Ch2 Q15 — *hoàn thành 2026-06-12*
- Đổi đáp án Q15 từ **A** → **C** ("Xây dựng quan hệ với nhà cung cấp").
- File: `subjects/Mua và quản trị nguồn cung/solutions/mua-va-quan-tri-nguon-cung-luyen-tap-trac-nghiem-chuong-2_solution.md`. Đã cập nhật bảng đáp án nhanh, phần giải thích chi tiết (trích bài giảng dòng 1085–1117), `review_round: 1`, và đính chính trong file `_review.md` tương ứng.

### [T-20260611-02] Mua & QTNC — Ch4 Q12 — *hoàn thành 2026-06-12*
- Đổi đáp án Q12 từ **A** → **B** ("Quan hệ đồng bộ – chiến lược").
- File: `subjects/Mua và quản trị nguồn cung/solutions/mua-va-quan-tri-nguon-cung-luyen-tap-trac-nghiem-chuong-4_solution.md`. Đã cập nhật bảng đáp án, phần giải thích chi tiết (trích bài giảng dòng 2580–2592), `review_round: 1`, đính chính trong `_review.md` Ch4.

### [T-20260611-03] Mua & QTNC — Ch4 Q22 — *hoàn thành 2026-06-12*
- Đổi đáp án Q22 từ **B** → **A** (Xác định / Đánh giá / Phân tích / Xử lý / Giám sát rủi ro).
- Cùng file solution với T-02; đã trích nguyên văn bài giảng dòng 3470–3472 trong phần giải thích chi tiết. Đính chính trong `_review.md` Ch4.

### [T-20260611-04] Mua & QTNC — Ch5 Q13 — *hoàn thành 2026-06-12*
- Đổi đáp án Q13 từ **A** → **C** ("Người phê duyệt quyết định" – KHÔNG thuộc 4 chức trách SOD).
- File: `subjects/Mua và quản trị nguồn cung/solutions/mua-va-quan-tri-nguon-cung-luyen-tap-trac-nghiem-chuong-5_solution.md`. Trích bài giảng dòng 4792–4802. `review_round: 1`. Đính chính trong `_review.md` Ch5.

### [T-20260611-05] QT Marketing 1 — Ch5 Q3 — *hoàn thành 2026-06-12*
- Đổi đáp án Q3 từ **C** → **B** ("Tăng cường quảng cáo duy trì nhận diện thương hiệu" – chiến lược growth stage).
- File: `subjects/Quản trị marketing/solutions/quan-tri-marketing-1-luyen-tap-trac-nghiem-chuong-5_solution.md`. Cleanup luôn phần đề bài bị OCR mangled cho Q3 (thay bằng tiếng Việt sạch theo file `exercises/md/...Chương 5.md`). Trích bài giảng mục 5.4.2 (dòng 3741–3770). `review_round: 1`. Đính chính trong `_review.md` Ch5 QT Marketing.

### [T-20260611-06] QT Marketing 1 — Ch3 Q29 (vi/vĩ mô) — *hoàn thành 2026-06-12*
- Soi PDF gốc (Trang 15) → đề thực sự là "KHÔNG phải yếu tố thuộc môi trường **vĩ mô**" (OCR sai thành "vi mô").
- Đã sửa file `subjects/Quản trị marketing/exercises/md/Quản trị marketing 1_Luyện tập trắc nghiệm Chương 3.md` (Q29) cho khớp PDF.
- Solution Q29 giữ đáp án **B** ("Môi trường cạnh tranh" — thuộc vi mô). Cleanup luôn phần đề OCR mangled trong solution. `review_round: 1`.

### [T-20260611-07] QT Marketing 1 — Ch3 Q33 (vai trò trung tâm mua) — *hoàn thành 2026-06-12*
- Soi PDF gốc (Trang 17) → đề thực sự có cả C "Người quản lý" và D "Người giám sát" — **OCR đúng, đề thiết kế tồi** (2 đáp án "không phải" 7 vai trò).
- Solution Q33 giữ đáp án **D** theo bộ đáp án mẫu, nhưng đã thêm ghi chú ⚠️ rằng cả C và D đều không nằm trong 7 vai trò trung tâm mua (initiator/user/buyer/influencer/decider/gatekeeper/approver). Cleanup phần đề OCR mangled. Khi đi thi: chọn nhiều → cả C+D; chọn 1 → ưu tiên D.

### [T-20260613-01] Mua & QTNC Ch3 Q16/Q17/Q21 verify — *hoàn thành 2026-06-13*
- **Kết quả: KHÔNG có lỗi đáp án.** Cả 3 câu solver đã chọn **A**, sau verify với lecture đều ĐÚNG.
  - **Q16**: Lecture dòng 2073-2078 liệt kê 3 yếu tố lựa chọn mô hình (mục tiêu, lợi thế so sánh, năng lực NCC) → B/C/D. A "NCC chịu trách nhiệm duy trì dự trữ" là đặc trưng VMI (dòng 2039-2044), không nằm trong list → đề "KHÔNG bao gồm" → A đúng.
  - **Q17**: Lecture dòng 2378-2389 list 4 lợi ích hữu hình + 3 vô hình của TCO; "Cải thiện chiến lược mua" KHÔNG có ở cả 2 nhóm → đề "KHÔNG bao gồm" → A đúng.
  - **Q21**: "Cải thiện giao tiếp nội bộ" thuộc vô hình (dòng 2387), không thuộc hữu hình → đề "hữu hình KHÔNG có" → A đúng.
- **Nguyên nhân nghi vấn ở round 2**: phần "Lời giải chi tiết" boilerplate không trích dòng → reviewer không tìm thấy bằng chứng nên nghi sai. Sau verify trực tiếp: vấn đề thực tế là chất lượng lập luận, không phải đáp án.
- Đã update `_review.md` Ch3 Mua & QTNC (round 3, score 7.0 REVISE_MINOR thay vì 6.1 REVISE).

### [T-20260613-02] QT Marketing 1 — Ch3 OCR confusables — *hoàn thành 2026-06-13*
- **Mở rộng từ scope cũ**: không chỉ Q20 mà re-extract toàn bộ 35 câu từ PDF gốc bằng vision (PDF Ch3 text-based, hash khớp). Sửa các đoạn OCR mangled ở Q3, Q14, Q20, Q26, Q33.
- Đã áp dụng skill mới: flag `[VERIFY_OCR: vi/vĩ — PDF gốc trang N]` cho **5 câu** chứa cặp vi/vĩ mô (Q8, Q20, Q24, Q29, Q32). Front-matter ghi `confusables_flagged: 5`.
- File: `subjects/Quản trị marketing/exercises/md/Quản trị marketing 1_Luyện tập trắc nghiệm Chương 3.md`.
- Solver tương lai khi giải Ch3 sẽ thấy các flag này → phải dừng verify với PDF gốc trước khi chọn đáp án. Cycle quá trình lỗi đã đóng.

### [T-20260613-03] Nâng cấp skill MCQ + OCR confusables + dup detection — *hoàn thành 2026-06-13*
- **Mục tiêu**: fix root-cause cho 3 pattern lỗi lặp lại (boilerplate giải MCQ, OCR nhầm dấu tiếng Việt, không có cơ chế tự phát hiện template clone). Không retroactive sửa solution cũ.
- **Skill upgrade**:
  - `skills/exercise-solver/SKILL.md`: thêm "Cấu trúc bắt buộc cho TRẮC NGHIỆM (MCQ)" — override template 8 phần, bắt buộc per-option analysis A/B/C/D + trích `dòng X-Y` mỗi câu + "Sai lầm thường gặp" riêng cho từng câu + check OCR confusables.
  - `skills/answer-reviewer/SKILL.md`: cập nhật rubric tiêu chí 2 (Logic) + thêm "Tiêu chí bổ sung cho bài MCQ" (4 check: per-option, cite-line, sai lầm riêng, OCR verify).
  - `skills/pdf-to-md/SKILL.md`: thêm "Bước 3.1: Cảnh báo OCR confusables tiếng Việt" — danh sách 9 cặp confusable (vi/vĩ, sỉ/sĩ, lý/ly, lỗ/lô, hoàn/hoàng, nhặt/nhật, chỉ/chí, sản/sàn, mã/mả) + rule chèn flag inline `[VERIFY_OCR: ...]` + tín hiệu 2 phương án MCQ trùng chữ → flag.
  - `prompts/solver_template.md` + `prompts/reviewer_checklist.md`: thêm note + section MCQ tương ứng.
- **Script upgrade**: `scripts/check-project.ps1` thêm 2 detector boilerplate:
  - **Cross-file**: Jaccard 5-gram ≥85% giữa các `_review.md` / `_solution.md` cùng môn.
  - **Intra-file**: 10-gram lặp ≥5 lần trong cùng 1 file (pattern phổ biến nhất ở solver MCQ).
  - Verify chạy thực tế: bắt đúng QT Marketing (top phrase x96-105) + Mua & QTNC (x45-78), không false-positive ở các môn template-rich khác (Khởi sự kinh doanh).
- **Cập nhật 2026-06-28**: việc viết lại solution cũ ở [T-20260611-08] và OCR ghép/cắt QT Marketing [T-20260611-09] đều đã hoàn thành.

### [T-20260612-01] Dup detection cho check-project.ps1 — *hoàn thành 2026-06-13 (gộp với T-20260613-03)*
- Đã implement trong `scripts/check-project.ps1` (functions: `Get-NormalizedBody`, `Get-ShingleSet`, `Get-JaccardSimilarity`, `Find-BoilerplateDuplicates`, `Get-IntraFileRepetition`, `Find-IntraFileBoilerplate`).
- Audit toàn project lần đầu sau khi enable: 6 môn x ~5 chương = 11 file MCQ solution bị flag là boilerplate nặng. Khớp pattern đã ghi nhận trong T-20260611-08 và T-20260611-10.

### [T-20260611-10] Viết lại 11 file _review.md theo rubric thực sự — *hoàn thành 2026-06-13*
- Đã rewrite hoàn chỉnh 11 file `_review.md` (review_round 2) — không còn là clone template:
  - **Mua & QTNC**: Ch1 (7.0 REVISE), Ch2 (6.8 REVISE), Ch3 (6.1 REVISE), Ch4 (6.5 REVISE), Ch5 (6.8 REVISE), Ch6 (7.0 REVISE).
  - **QT Marketing**: Ch1 (3.3 REVISE), Ch2 (6.4 REVISE), Ch3 (7.5 REVISE), Ch4 (5.3 REVISE), Ch5 (7.2 REVISE).
- Mỗi review độc lập: tự giải 8–11 câu mẫu trước khi đọc solution; đối chiếu với bài giảng (có dòng); chấm rubric 5 tiêu chí.
- Phát hiện thêm 2 nghi vấn mới (tách thành T-20260613-01 và T-20260613-02 ở section trên).
- **Pattern lỗi chung khắp 11 chương**: 100% solution dùng boilerplate "không khớp trọng tâm khái niệm" cho phương án sai, "Sai lầm thường gặp" giống nhau khắp các câu → khẳng định lại nhu cầu của [T-20260611-08] (rewrite lời giải chi tiết).

## ❌ Bỏ qua

_(Trống.)_

### [T-20260914-01] Tiếng Anh thương mại 2 — cần transcript audio để chốt câu Listening — *pending*
- User đã thêm 9 file audio vào `subjects/Tiếng Anh thương mại 2/exercises/audio/`:
  - `chapter 5  audio 1.mp3`, `chapter 5 audio 2.mp3`
  - `chapter 6 audio 1.mp3`, `chapter 6 audio 2.mp3`
  - `chapter 7 audio 1.mp3`, `chapter 7 audio 2.mp3`
  - `chapter 8 audio 1.mp3`, `chapter 8 audio 2.mp3`, `chapter 8 audio 3.mp3`
- Đã cập nhật `metadata.yaml` để có `media_types: ["video", "audio"]` và `audio_language: "en"`.
- Đã rewrite solution Unit 5–8 theo format có bảng đáp án nhanh + giải thích chi tiết từng câu; các câu Listening đã map với audio tương ứng nhưng script proof vẫn pending.
- Đã tạo lời giải draft cho phần không cần nghe:
  - `solutions/tieng-anh-thuong-mai-2-unit-5_solution.md`
  - `solutions/tieng-anh-thuong-mai-2-unit-6_solution.md`
  - `solutions/tieng-anh-thuong-mai-2-unit-7_solution.md`
  - `solutions/tieng-anh-thuong-mai-2-unit-8_solution.md`
  - `solutions/tieng-anh-thuong-mai-2-dap-an-tong-hop.md`
- ✅ Đã nhận `exercises/md/audio_transcript.md`, chuẩn hóa thành 9 file `_transcript.md`, và điền đáp án Listening cho Unit 5 câu 26–45, Unit 6 câu 26–45, Unit 7 câu 26–45, Unit 8 câu 26–55.
- ✅ Solution Unit 5–8 đã có audio file + transcript file + script proof ngắn cho từng câu Listening.
- ✅ Đã tạo venv `/tmp/be2-audio-venv`, cài `faster-whisper` + `static-ffmpeg`, transcribe trực tiếp 9 MP3 bằng `tiny.en`, và so sánh với transcript user cung cấp.
- ✅ `audio_transcript_review.md` hiện là `PASS_MP3_VERIFIED`; solution/review Unit 5–8 đã chuyển sang trạng thái `draft_audio_mp3_verified` / `PASS_MP3_VERIFIED`.
- Ghi chú: Whisper tiny có thể khác dấu câu/segmentation, nhưng keyword overlap đủ cao và nội dung chính khớp cả 9 file.


### [T-20260915-03] Tiếng Anh thương mại 2 — cleanup boilerplate explanations — *hoàn thành 2026-09-15*
- Đã rewrite explanation trong solution Unit 5–8 để không còn cụm lặp “vì đây là từ/cấu trúc đúng...”.
- Audit: Unit 5/6/7/8 có số giải thích unique bằng đúng số câu; repeat_groups = 0.
