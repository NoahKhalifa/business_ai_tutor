---
source_pdf: "TXBMGM0411_QTRR_Baigiangtext.pdf"
source_md: "TXBMGM0411_QTRR_Baigiangtext.md"
source_hash: "sha256:d61f09957e5b980e3d11ecf9c2ce8b92cd9c96811861ad9c656dae8aa88b36a4"
summarized_at: "2026-11-15T10:10:00+07:00"
subject: "quan-tri-rui-ro"
doc_type: "lecture_summary"
chapters: 5
total_pages: 131
visual_aids: true
---

# Tóm tắt bài giảng Quản trị rủi ro

> Bản tóm tắt bao quát đủ 5 chương. Bản Markdown gốc có nhiều cờ OCR; khi trích dẫn thuật ngữ hoặc nội dung pháp lý cần đối chiếu [bài giảng đầy đủ](./TXBMGM0411_QTRR_Baigiangtext.md) và PDF gốc.

## Ký hiệu ghi nhớ

| Ký hiệu | Ý nghĩa |
|---|---|
| 🔵 | Khái niệm/phân loại |
| 🟢 | Quy trình/biện pháp chủ động |
| 🟡 | Điểm đánh đổi |
| 🔴 | Cảnh báo/lỗi dễ mắc |
| 🧮 | Công thức/thước đo |
| 🧠 | Mẹo nhớ nhanh |

## Bản đồ giáo trình

```mermaid
flowchart LR
    A[1. Nền tảng rủi ro] --> B[2. Nhận dạng và phân tích]
    B --> C[3. Kiểm soát và tài trợ]
    C --> D[4. Rủi ro nhân lực]
    C --> E[5. Rủi ro tài sản]
    D -. dữ liệu mới .-> B
    E -. dữ liệu mới .-> B
    classDef concept fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef process fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef apply fill:#fef3c7,stroke:#d97706,color:#78350f
    class A concept
    class B,C process
    class D,E apply
```

| Chương | Phạm vi | Câu hỏi trung tâm |
|---|---|---|
| 1 | Khái niệm, đặc trưng, phân loại, vai trò, quy trình, nguyên tắc | Vì sao phải quản trị rủi ro có hệ thống? |
| 2 | Nguồn, đối tượng, phương pháp nhận dạng; nguyên nhân, tổn thất, ma trận | Rủi ro nào tồn tại và ưu tiên ra sao? |
| 3 | Kiểm soát, tài trợ và phục hồi | Giảm tổn thất và chuẩn bị nguồn bù đắp thế nào? |
| 4 | Rủi ro nhân lực và khung PTEM | Con người và hệ thống công việc tạo rủi ro gì? |
| 5 | Rủi ro tài sản và tổn thất trực tiếp/gián tiếp | Bảo vệ và khôi phục tài sản thế nào? |

## Chương 1 — Tổng quan về rủi ro và quản trị rủi ro

### 1.1. Khái niệm và đặc trưng

🔵 **Rủi ro** là biến cố không chắc chắn; nếu xảy ra có thể làm sai lệch mục tiêu và gây tổn thất. Một số cách tiếp cận rộng xét cả cơ hội, nhưng giáo trình tập trung chủ yếu vào khả năng bất lợi.

Hai đặc trưng nền tảng:

- **Tần suất:** số lần hoặc khả năng xảy ra trong một khoảng thời gian.
- **Biên độ:** mức độ nghiêm trọng/tổn thất của mỗi lần xảy ra.

🧮 Thước đo khái quát để xếp hạng:

$$Mức\ độ\ rủi\ ro \approx Xác\ suất\ (hoặc\ tần\ suất) \times Mức\ độ\ tác\ động$$

Đây là khung ưu tiên, không phản ánh trọn vẹn rủi ro phụ thuộc, chuỗi tổn thất hoặc sự kiện hiếm nhưng thảm họa.

### 1.2. Phân loại

| Tiêu chí | Nhóm chính | Ý nghĩa quản trị |
|---|---|---|
| Kết quả | Thuần túy / suy đoán | Thuần túy chỉ mất hoặc không mất; suy đoán có thể lời, hòa hoặc lỗ |
| Khả năng phân tán | Có thể / không thể phân tán | Hỗ trợ quyết định đa dạng hóa/chia sẻ |
| Phạm vi | Cơ bản / riêng biệt | Tác động rộng hay gắn với một chủ thể |
| Nguồn | Tự nhiên, chính trị, kinh tế, xã hội, công nghệ, pháp lý, nội bộ | Tổ chức việc rà soát |
| Đối tượng | Tài sản, nhân lực, trách nhiệm, hoạt động… | Gắn với chủ sở hữu và biện pháp xử lý |

🟡 Một rủi ro có thể thuộc nhiều nhóm; phân loại là công cụ quản trị, không phải mục đích cuối.

### 1.3. Quản trị rủi ro

Quản trị rủi ro là quá trình liên tục, có hệ thống nhằm nhận dạng, phân tích/đo lường, kiểm soát và tài trợ rủi ro để giảm tổn thất, duy trì hoạt động và hỗ trợ đạt mục tiêu.

```mermaid
flowchart LR
    I[Nhận dạng] --> A[Phân tích]
    A --> C[Kiểm soát]
    C --> F[Tài trợ]
    F --> M[Giám sát và cập nhật]
    M --> I
    classDef blue fill:#dbeafe,stroke:#2563eb
    classDef green fill:#dcfce7,stroke:#16a34a
    classDef yellow fill:#fef3c7,stroke:#d97706
    class I,A blue
    class C green
    class F,M yellow
```

Vai trò: bảo vệ con người và tài sản; giảm gián đoạn; ổn định kết quả; hỗ trợ lựa chọn chiến lược; sử dụng nguồn lực hiệu quả; bảo vệ uy tín; tăng khả năng phục hồi.

Ba nguyên tắc:

1. Không chấp nhận rủi ro không cần thiết.
2. Ra quyết định ở cấp có thẩm quyền và đủ thông tin.
3. Tích hợp quản trị rủi ro vào hoạch định và vận hành.

Quản trị rủi ro liên hệ hai chiều với quản trị chiến lược và hoạt động: chiến lược xác định mức chấp nhận; dữ liệu rủi ro giúp điều chỉnh chiến lược; hoạt động hàng ngày vừa phát sinh vừa kiểm soát rủi ro.

🧠 **Mẹo nhớ:** **Nhận – Phân – Kiểm – Tài – Theo**.

## Chương 2 — Nhận dạng và phân tích rủi ro

### 2.1. Nhận dạng rủi ro

Nhận dạng là quá trình liên tục, có hệ thống để xác định rủi ro, nguồn, nguyên nhân, đối tượng chịu rủi ro và dạng tổn thất. Kết quả nên là **danh mục rủi ro** có mô tả, chủ sở hữu và dữ liệu ban đầu.

Hai cơ sở rà soát:

- **Theo nguồn:** tự nhiên, chính trị-pháp luật, kinh tế, xã hội, công nghệ; khách hàng, nhà cung cấp, đối thủ; con người, quy trình, hệ thống, quản trị nội bộ.
- **Theo đối tượng:** tài sản, nhân lực, trách nhiệm pháp lý, hoạt động và các mục tiêu liên quan.

| Phương pháp | Công dụng | Hạn chế chính |
|---|---|---|
| Checklist/bảng liệt kê | Rà nhanh rủi ro quen thuộc | Dễ bỏ rủi ro mới |
| Phân tích báo cáo | Khai thác dữ liệu tài chính, vận hành, sự cố | Thiên về quá khứ |
| Sơ đồ/lưu đồ | Thấy điểm rủi ro theo quy trình | Cần mô tả quy trình đúng |
| Thanh tra hiện trường | Phát hiện nguy cơ thực tế | Phụ thuộc thời điểm/người kiểm tra |
| Nghiên cứu hợp đồng | Rà nghĩa vụ, loại trừ, chuyển giao | Cần chuyên môn |
| Phỏng vấn/chuyên gia | Khai thác tri thức ẩn | Có thiên lệch nhận thức |
| Dữ liệu tổn thất/dự báo | Nhận xu hướng, dấu hiệu sớm | Cần dữ liệu tốt |

🟢 Cần kết hợp nhiều phương pháp, thực hiện thường xuyên, ghi cả rủi ro chưa từng xảy ra và cập nhật khi môi trường/quy trình thay đổi.

### 2.2. Phân tích rủi ro

Phân tích làm rõ:

1. **Hiểm họa/mối nguy và nguyên nhân:** điều kiện làm tăng khả năng hoặc mức tổn thất; có thể là vật chất, đạo đức, tinh thần/tâm lý, pháp lý.
2. **Tần suất/xác suất:** xảy ra thường xuyên đến mức nào.
3. **Tổn thất/biên độ:** trực tiếp, gián tiếp; hữu hình, vô hình; tức thời, kéo dài.

```mermaid
flowchart LR
    S[Nguồn] --> H[Hiểm họa/nguyên nhân]
    H --> E[Biến cố]
    E --> L[Tổn thất trực tiếp]
    L --> I[Tổn thất gián tiếp]
    classDef red fill:#fee2e2,stroke:#dc2626
    classDef yellow fill:#fef3c7,stroke:#d97706
    class S,H,E red
    class L,I yellow
```

### 2.3. Ma trận tần suất – biên độ

|  | Biên độ thấp | Biên độ cao |
|---|---|---|
| **Tần suất cao** | Nhóm III: phòng ngừa, quy trình, ngân sách thường xuyên | **Nhóm I: ưu tiên cao nhất; giảm cả hai trục** |
| **Tần suất thấp** | Nhóm IV: có thể chấp nhận/theo dõi | Nhóm II: khẩn cấp, chuyển giao/tài trợ, phục hồi |

🔴 “Hiếm khi” không có nghĩa “không quan trọng”. Rủi ro tần suất thấp nhưng biên độ cực cao có thể đe dọa sự tồn tại doanh nghiệp.

🧠 **Mẹo nhớ phân tích:** **Nguồn – Nguyên – Suất – Thiệt**.

## Chương 3 — Kiểm soát và tài trợ rủi ro

### 3.1. Phân biệt

| Nội dung | Kiểm soát | Tài trợ |
|---|---|---|
| Câu hỏi | Giảm khả năng/mức tổn thất thế nào? | Lấy nguồn lực nào bù đắp? |
| Trọng tâm | Tần suất và biên độ | Tiền, nguồn lực, phân bổ tổn thất |
| Ví dụ | An toàn, dự phòng, phân tán | Quỹ, bảo hiểm, vay, hợp đồng |

🟡 Một biện pháp có thể có hai vai trò. Bảo hiểm là tài trợ, nhưng điều kiện phòng ngừa trong hợp đồng cũng thúc đẩy kiểm soát.

### 3.2. Biện pháp kiểm soát

| Biện pháp | Mục tiêu | Đánh đổi |
|---|---|---|
| Né tránh | Không tham gia/loại bỏ hoạt động | Có thể bỏ cơ hội |
| Ngăn ngừa | Giảm xác suất/tần suất | Chi phí duy trì |
| Giảm thiểu | Giảm mức nghiêm trọng khi xảy ra | Cần năng lực ứng phó |
| Chuyển giao kiểm soát | Giao cho bên kiểm soát tốt hơn | Vẫn phải giám sát |
| Phân tán/chia sẻ | Tránh tập trung vào một điểm | Tăng phức tạp |
| Chấp nhận có kiểm soát | Giữ trong mức cho phép | Phải có ngưỡng và theo dõi |

Có thể can thiệp vào **nguồn nguy hiểm**, **môi trường truyền dẫn** và **đối tượng chịu tác động**. Biện pháp cần hợp pháp, khả thi, hiệu quả chi phí và không tạo rủi ro thứ cấp lớn hơn.

### 3.3. Tài trợ rủi ro

- **Lưu giữ/tự tài trợ:** ngân sách, quỹ dự phòng, dự phòng kế toán, vay hoặc tài sản thanh khoản; phù hợp với tổn thất dự đoán được và trong khả năng chịu đựng.
- **Chuyển giao:** bảo hiểm hoặc phi bảo hiểm qua hợp đồng, thuê ngoài, bảo lãnh…; phải đọc phạm vi, loại trừ, giới hạn và trách nhiệm còn lại.
- Có thể kết hợp giữ phần tổn thất nhỏ và chuyển giao phần thảm họa.

🔴 Mua bảo hiểm không có nghĩa đã quản trị xong: bảo hiểm không tự khôi phục con người, uy tín, dữ liệu, khách hàng hoặc thời gian gián đoạn.

### 3.4. Kế hoạch phục hồi

Năm giai đoạn: (1) khởi động và xác định phạm vi; (2) phân tích tác động, nguồn lực, phương án; (3) xây dựng và triển khai; (4) quản lý/cập nhật; (5) kiểm tra, diễn tập, cải tiến.

```mermaid
flowchart LR
    A[Ưu tiên chức năng sống còn] --> B[Thời gian phục hồi]
    B --> C[Chuẩn bị người, nơi, dữ liệu, tiền]
    C --> D[Ứng phó và khôi phục]
    D --> E[Diễn tập và cải tiến]
    E --> A
    classDef recovery fill:#dcfce7,stroke:#16a34a
    class A,B,C,D,E recovery
```

🧠 **Kiểm soát giảm mất; tài trợ trả mất; phục hồi nối lại hoạt động.**

## Chương 4 — Quản trị rủi ro nhân lực

### 4.1. Khái niệm và phạm vi

Rủi ro nhân lực là biến cố không chắc chắn liên quan con người và công việc, có thể gây thương tích, bệnh tật, mất người, giảm năng suất, vi phạm, gián đoạn hoặc tổn thất. Có thể phát sinh từ tuyển dụng, bố trí, đào tạo, đãi ngộ, quan hệ lao động, an toàn, thay thế và chấm dứt lao động.

### 4.2. Khung PTEM

```mermaid
flowchart TD
    P[People: Con người] --> R[Rủi ro nhân lực]
    T[Task: Nhiệm vụ] --> R
    E[Environment: Môi trường] --> R
    M[Material: Máy móc/vật chất] --> R
    classDef risk fill:#fee2e2,stroke:#dc2626
    classDef factor fill:#dbeafe,stroke:#2563eb
    class R risk
    class P,T,E,M factor
```

| Nhóm | Câu hỏi rà soát | Ví dụ |
|---|---|---|
| People | Năng lực, sức khỏe, thái độ phù hợp? | Thiếu kỹ năng, mệt mỏi |
| Task | Công việc rõ, vừa sức, ít xung đột? | Mơ hồ vai trò, quá tải |
| Environment | Môi trường vật lý/tâm lý an toàn? | Ồn, áp lực, quấy rối |
| Material | Công cụ, máy móc, vật tư phù hợp? | Thiết bị lỗi, thiếu bảo hộ |

Nhận dạng xét mối nguy, nguồn, biểu hiện, nhóm chịu tác động và quy trình nhân sự. Phân tích làm rõ xác suất, hậu quả với cá nhân và tổ chức, tổn thất trực tiếp/gián tiếp, khả năng lan truyền.

### 4.3. Kiểm soát và tài trợ

Kiểm soát: loại bỏ nguyên nhân quá nguy hiểm; tuyển/bố trí phù hợp; chuẩn hóa; đào tạo; giám sát; thiết kế công việc/môi trường; bảo hộ; chăm sóc sức khỏe; kế nhiệm; phân tách nhiệm vụ; kênh báo cáo; văn hóa học từ sự cố.

Tài trợ: quỹ/dự phòng; bảo hiểm; hỗ trợ y tế/thu nhập; nguồn lực thay thế; chuyển giao một phần qua hợp đồng nhưng không né nghĩa vụ pháp lý và đạo đức.

Chỉ báo có thể gồm tần suất tai nạn, ngày công mất, nghỉ việc, vắng mặt, lỗi, khiếu nại, đào tạo và vị trí thiếu kế nhiệm. Phải giải thích theo bối cảnh, tránh tạo động cơ che giấu sự cố.

🧠 Không chỉ hỏi “ai sai”; hãy rà cả **Người – Việc – Môi – Vật**.

## Chương 5 — Quản trị rủi ro tài sản

### 5.1. Tài sản và rủi ro tài sản

Tài sản có thể lưu động/cố định, hữu hình/vô hình, tài chính, dữ liệu, quyền sở hữu trí tuệ… Rủi ro tài sản là khả năng tài sản bị mất, hư hỏng, giảm giá trị, chiếm dụng, sử dụng kém hiệu quả hoặc gây gián đoạn.

| Loại tài sản | Rủi ro cần rà soát |
|---|---|
| Tiền/khoản phải thu | Gian lận, thất thoát, nợ khó đòi, thanh khoản |
| Hàng tồn kho | Mất, hỏng, lỗi thời, cháy nổ, tồn quá mức |
| Nhà xưởng/máy móc | Hỏng, thiên tai, tai nạn, gián đoạn |
| Tài sản tài chính | Thị trường, tín dụng, lãi suất |
| Tài sản vô hình/dữ liệu | Xâm phạm quyền, mất dữ liệu/bí mật, uy tín |

### 5.2. Nhận dạng và phân tích

Nhận dạng chỉ ra nguồn, nguyên nhân/hiểm họa, nguy cơ, đối tượng tài sản, trạng thái và chuỗi phụ thuộc. Phương pháp gồm phân tích hồ sơ/báo cáo; kiểm kê/hiện trường; phân tích quy trình; dự báo; chuyên gia; dữ liệu sự cố/bảo trì.

| Tổn thất | Nội dung | Ví dụ |
|---|---|---|
| Trực tiếp | Giá trị mất/hỏng và xử lý ngay | Máy cháy, hàng hỏng |
| Gián tiếp | Hậu quả do tài sản không hoạt động | Mất doanh thu, giao hàng trễ |
| Vô hình/dài hạn | Uy tín, dữ liệu, quan hệ, cơ hội | Mất niềm tin, lộ bí mật |

🔴 Không chỉ tính giá thay thế tài sản; phải xét gián đoạn, trách nhiệm, chi phí khẩn cấp và uy tín.

### 5.3. Kiểm soát và tài trợ

Kiểm soát: né tránh; bảo trì/ngăn ngừa; bảo vệ vật lý, phân quyền, sao lưu; ứng cứu; phân tán tài sản/nguồn/địa điểm; chuyển giao hoạt động khi bên khác kiểm soát tốt hơn.

Tài trợ: ngân sách/quỹ/dự phòng; thanh lý/điều chuyển; vay; bảo hiểm; chuyển giao qua hợp đồng. Cần chuẩn bị hồ sơ tài sản, định giá, bằng chứng tổn thất và thủ tục kích hoạt.

```mermaid
flowchart LR
    A[Danh mục tài sản] --> B[Nhận dạng]
    B --> C[Đo tần suất và biên độ]
    C --> D[Kiểm soát]
    D --> E[Tài trợ]
    E --> F[Khôi phục/cập nhật]
    F --> A
    classDef asset fill:#fef3c7,stroke:#d97706
    class A,B,C,D,E,F asset
```

🧠 **Có gì – Hỏng vì đâu – Mất bao nhiêu – Chặn thế nào – Tiền ở đâu – Khôi phục ra sao.**

## Bảng quyết định nhanh

| Tần suất | Biên độ | Hướng ưu tiên |
|---|---|---|
| Cao | Cao | Tránh/thiết kế lại; giảm mạnh cả hai trục; báo cáo cấp cao |
| Thấp | Cao | Kế hoạch khẩn cấp/phục hồi; chuyển giao; dự phòng |
| Cao | Thấp | Chuẩn hóa, tự động hóa, đào tạo; ngân sách thường xuyên |
| Thấp | Thấp | Chấp nhận có kiểm soát, theo dõi định kỳ |

## Các cặp dễ nhầm

| Cặp | Khác biệt cốt lõi |
|---|---|
| Nguồn / nguyên nhân | Môi trường/lĩnh vực phát sinh / điều kiện cụ thể dẫn tới biến cố |
| Hiểm họa / biến cố / tổn thất | Điều kiện nguy hiểm / sự kiện xảy ra / hậu quả |
| Tần suất / biên độ | Khả năng hoặc số lần / mức nghiêm trọng |
| Kiểm soát / tài trợ | Giảm xác suất-hậu quả / chuẩn bị nguồn lực chi trả |
| Né tránh / chuyển giao | Không thực hiện / vẫn thực hiện nhưng giao một phần |
| Lưu giữ chủ động / thụ động | Biết và chuẩn bị / không nhận ra hoặc không chuẩn bị |
| Trực tiếp / gián tiếp | Thiệt hại ngay / hậu quả kéo theo |

## Tờ ôn tập 60 giây

1. Hai trục: **tần suất × biên độ**.
2. Chu trình: **Nhận – Phân – Kiểm – Tài – Theo**.
3. Nhận dạng theo **nguồn + đối tượng**, kết hợp nhiều phương pháp.
4. Phân tích: **Nguồn – Nguyên – Suất – Thiệt**.
5. Kiểm soát giảm xác suất/tác động; tài trợ chuẩn bị nguồn bù đắp.
6. Rủi ro hiếm nhưng thảm họa vẫn cần phục hồi.
7. Nhân lực: **People – Task – Environment – Material**.
8. Tài sản: tính cả tổn thất trực tiếp, gián tiếp, vô hình.

## Câu hỏi tự kiểm tra

1. Vì sao phải kết hợp tần suất và biên độ?
2. Phân biệt rủi ro thuần túy và suy đoán.
3. Lập bộ phương pháp nhận dạng cho một quy trình.
4. Xử lý rủi ro tần suất thấp, biên độ cao thế nào?
5. Phân biệt kiểm soát và tài trợ.
6. Khi nào nên lưu giữ thay vì chuyển giao?
7. Kế hoạch phục hồi cần nguồn lực nào?
8. Dùng PTEM cho một vị trí công việc.
9. Vì sao không nên quy mọi rủi ro nhân lực cho lỗi cá nhân?
10. Phân tích tổn thất khi máy chủ quan trọng ngừng hoạt động.

## Liên kết

- [Bài giảng Markdown đầy đủ](./TXBMGM0411_QTRR_Baigiangtext.md)
- [PDF gốc](../pdf/TXBMGM0411_QTRR_Baigiangtext.pdf)
