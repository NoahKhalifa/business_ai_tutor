---
source_pdf: "TXCEMG4211_QTSX_Baigiangtext.pdf"
source_md: "TXCEMG4211_QTSX_Baigiangtext.md"
source_hash: "sha256:0669f87e058fb3718c9a33729aa99ede892aacf8409ca16ada32fc05460d86e2"
summarized_at: "2026-11-15T07:30:00Z"
updated_at: "2026-11-15T10:25:00+07:00"
subject: "quan-tri-san-xuat"
doc_type: "lecture_summary"
chapters: 9
total_pages: 41
visual_aids: true
---

# Tóm tắt bài giảng Quản trị sản xuất (TXCEMG4211)

> **Mục đích**: file này tóm tắt 9 chương bài giảng chính để solver biết nhanh "khái niệm A nằm ở chương N, công thức B ở chương M". Khi cần chi tiết, mở file `TXCEMG4211_QTSX_Baigiangtext.md` và tra cứu theo số dòng.
>
> **Cấu trúc 9 chương**:
> 1. Tổng quan về quản trị sản xuất
> 2. Dự báo nhu cầu sản phẩm
> 3. Thiết kế sản phẩm, lựa chọn quá trình sản xuất và hoạch định công suất
> 4. Xác định địa điểm sản xuất của doanh nghiệp
> 5. Bố trí mặt bằng sản xuất
> 6. Hoạch định nhu cầu và tổ chức mua nguyên vật liệu
> 7. Lập lịch trình sản xuất
> 8. Quản trị dự trữ
> 9. Quản lý chất lượng trong sản xuất

## Ký hiệu và bản đồ ghi nhớ

| Ký hiệu | Ý nghĩa |
|---|---|
| 🔵 | Khái niệm/hệ thống sản xuất |
| 🟢 | Quy trình và quyết định tác nghiệp |
| 🟡 | Điểm đánh đổi cần cân bằng |
| 🔴 | Lỗi/rủi ro vận hành |
| 🧮 | Công thức và tính toán |
| 🏭 | Ứng dụng trong hệ thống sản xuất |

```mermaid
flowchart LR
    A[1. Hệ thống] --> B[2. Dự báo]
    B --> C[3. Sản phẩm, quá trình, công suất]
    C --> D[4. Địa điểm]
    D --> E[5. Mặt bằng]
    E --> F[6. Vật liệu và mua hàng]
    F --> G[7. Lập lịch]
    G --> H[8. Dự trữ]
    H --> I[9. Chất lượng]
    I -. cải tiến .-> B
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef yellow fill:#fef3c7,stroke:#d97706,color:#78350f
    class A,B,C blue
    class D,E,F,G,H green
    class I yellow
```

🧠 **Chuỗi nhớ 9 chương:** **Hiểu – Báo – Thiết – Điểm – Bố – Vật – Lịch – Kho – Chất**.

---

## Chương 1 — Tổng quan về quản trị sản xuất

### 1.1 Khái niệm nền tảng

- **Sản xuất** (dòng 21-25): quá trình biến đổi yếu tố đầu vào → sản phẩm/dịch vụ đầu ra nhằm đáp ứng yêu cầu thị trường. Bốn yếu tố cơ bản: **đầu vào, quá trình biến đổi, đầu ra, phản hồi**.
- **Ba cấp độ sản xuất** (dòng 29-30): sơ chế (bậc 1), công nghiệp chế biến (bậc 2), công nghiệp dịch vụ (bậc 3).
- **Quản trị sản xuất** (dòng 34-35): quá trình thiết kế, hoạch định, tổ chức điều hành và kiểm soát hệ thống sản xuất nhằm thực hiện mục tiêu đã xác định.
- **4 mục tiêu cơ bản** (dòng 37-38): **chi phí, chất lượng, tốc độ, linh hoạt**.
- **Vị trí trong doanh nghiệp** (dòng 42-45): sản xuất là một trong những **phân hệ chính** (cùng mua hàng, marketing, tài chính/kế toán, nhân lực), có ý nghĩa quyết định đến việc tạo sản phẩm và giá trị gia tăng.

### 1.2 Lịch sử phát triển (dòng 55-71)

6 giai đoạn theo thứ tự:
1. Sản xuất thủ công (Craft production)
2. Sản xuất cơ khí và phân công lao động (Division of labor)
3. Các chi tiết có thể hoán đổi (Interchangeable parts)
4. Quản lý khoa học (Scientific management)
5. Sản xuất hàng loạt (Mass production)
6. Sản xuất tinh gọn (Lean production)

### 1.3 Xu hướng và thách thức mới (dòng 74-99)

- Toàn cầu hoá, thương mại điện tử, **cách mạng công nghiệp 4.0**, dịch vụ ngày càng quan trọng, cạnh tranh quốc tế, **phát triển bền vững**.

### 1.4 8 nội dung chủ yếu của quản trị sản xuất (dòng 101-199)

1. Dự báo nhu cầu sản phẩm
2. Thiết kế sản phẩm, lựa chọn quá trình và hoạch định công suất
3. Xác định địa điểm doanh nghiệp
4. Bố trí mặt bằng sản xuất
5. Hoạch định nhu cầu và tổ chức mua nguyên vật liệu
6. Lập lịch trình sản xuất
7. Quản trị dự trữ
8. Quản lý chất lượng trong sản xuất

> **Lưu ý**: 8 nội dung này tương ứng với 8 chương còn lại (Ch2-Ch9) của bài giảng.

---

## Chương 2 — Dự báo nhu cầu sản phẩm

### 2.1 Khái quát (dòng 211-269)

- **Khái niệm** (dòng 211-213): quá trình phân tích, đánh giá và dự đoán nhu cầu tương lai.
- **Vai trò** (dòng 217-219): giúp DN chủ động nắm bắt cơ hội, phòng ngừa rủi ro.
- **4 yêu cầu** (dòng 225-243):
  1. Dự báo luôn có sai số (không chính xác tuyệt đối).
  2. Yếu tố quá khứ tiếp tục ảnh hưởng tương lai.
  3. Dữ liệu càng đầy đủ → kết quả càng chính xác.
  4. **Ngắn hạn chính xác hơn dài hạn** (tỷ lệ nghịch với thời gian dự báo).
- **Quy trình 6 bước** (dòng 252-269): xác định mục tiêu → chọn sản phẩm → xác định độ dài thời gian → chọn phương pháp → thu thập thông tin & dự báo → kiểm soát sai số.

### 2.2 Phương pháp định tính (dòng 271-296)

| Phương pháp | Nguồn thông tin |
|---|---|
| Lấy ý kiến Ban điều hành | BGĐ, cán bộ quản lý các phòng ban |
| Lấy ý kiến lực lượng bán hàng | Lực lượng tiếp xúc trực tiếp khách hàng |
| Lấy ý kiến khách hàng | Khách hiện tại + tiềm năng |
| Lấy ý kiến chuyên gia (Delphi) | Chuyên gia dự báo, đặc biệt lĩnh vực công nghệ |

### 2.3 Phương pháp định lượng (dòng 298-575)

#### 2.3.1 Chuỗi thời gian — 4 thành phần (dòng 302-326)

1. **Xu hướng (Trend)**: tăng/giảm theo thời gian.
2. **Yếu tố thời vụ (Seasonal)**: biến động lặp lại theo định kỳ (thường 1 năm).
3. **Yếu tố chu kỳ (Cycle)**: biến động dài hạn (>1 năm), gắn với chu kỳ kinh tế hoặc vòng đời SP.
4. **Biến động ngẫu nhiên (Random)**: không theo quy luật.

#### 2.3.2 Các công thức dự báo theo chuỗi thời gian (dòng 328-466)

| Phương pháp | Công thức | Dòng |
|---|---|---|
| Bình quân đơn giản | $F_t = \frac{\sum D_i}{n}$ | 328-346 |
| Bình quân di động đơn giản | $F_t = \frac{\sum D_{t-i}}{n}$ | 348-366 |
| Bình quân di động có trọng số | $F_t = \frac{\sum D_{t-i} \cdot \alpha_{t-i}}{\sum \alpha_{t-i}}$ | 368-393 |
| San bằng mũ | $F_t = F_{t-1} + \alpha(D_{t-1} - F_{t-1})$ | 395-410 |
| Đường xu hướng | $Y_t = a + b \cdot t$ | 412-466 |

#### 2.3.3 Phương pháp nhân quả (dòng 468-575)

- **Hệ số tương quan r** (dòng 476-535): đo mức độ quan hệ tuyến tính giữa X và Y.
- **Phương trình hồi quy** $y = a + bx$ (dòng 537-575): với $b = \frac{S_{xy} - n\bar{x}\bar{y}}{S_{x^2} - n\bar{x}^2}$, $a = \bar{y} - b\bar{x}$.

### 2.4 Kiểm soát sai số (dòng 577-696)

#### 2.4.1 4 chỉ số đo lường sai số (dòng 579-680)

| Chỉ số | Công thức | Dòng |
|---|---|---|
| **MAD** (Mean Absolute Deviation) | $MAD = \frac{\sum |D_t - F_t|}{n}$ | 591-618 |
| **MSE** (Mean Square Error) | $MSE = \frac{\sum (D_t - F_t)^2}{n}$ | 620-644 |
| **MAPE** (Mean Absolute Percentage Error) | $MAPE = \frac{100}{n} \sum \left|\frac{D_t - F_t}{D_t}\right|$ | 646-661 |
| **MPE** (Mean Percentage Error) | $MPE = \frac{100}{n} \sum \frac{D_t - F_t}{D_t}$ | 663-680 |

#### 2.4.2 Tín hiệu theo dõi (Tracking Signal) (dòng 682-696)

$$TS = \frac{\sum(D_t - F_t)}{MAD}$$

---

## Chương 3 — Thiết kế sản phẩm, lựa chọn quá trình sản xuất và hoạch định công suất

### 3.1 Thiết kế sản phẩm (dòng 706-739)

- **Khái niệm** (dòng 710-712): hoạt động định hình, sáng tạo, đổi mới và tạo ra sản phẩm từ nhu cầu cần thỏa mãn.
- **Quy trình 4 bước** (dòng 716-718): hình thành ý tưởng → nghiên cứu khả thi → phát triển & thử nghiệm thiết kế ban đầu → phác thảo thiết kế chi tiết cuối cùng.
- **5 đặc trưng cần quan tâm** (dòng 722-734): Tính năng, Đặc tính, Độ tin cậy, Khả năng sử dụng, Tính thẩm mỹ.

### 3.2 Lựa chọn quá trình sản xuất (dòng 741-860)

#### 3.2.1 Phân loại theo số lượng & tính lặp lại (dòng 750-777)

- Sản xuất đơn chiếc/theo dự án (one-off)
- Sản xuất theo mẻ/lô (batch)
- Sản xuất hàng loạt (mass)
- Sản xuất liên tục (continuous flow)

#### 3.2.2 Phân loại theo tính liên tục (dòng 765-769)

- Sản xuất gián đoạn (job shop)
- Sản xuất theo dòng (flow shop)

#### 3.2.3 Phân loại theo đặc điểm chế tạo (dòng 771-777)

- Quá trình hội tụ, phân kỳ, hỗn hợp.

#### 3.2.4 Yếu tố chọn thiết bị/công nghệ (dòng 789-803)

Tính phù hợp, chi phí, nhân lực, nguyên liệu, tính thích ứng, phụ tùng thay thế, tác động môi trường.

#### 3.2.5 Phương pháp điểm hòa vốn (dòng 805-860)

- $TC = C_f + V \cdot C_v$
- $TR = V \cdot P$
- Tại điểm hòa vốn: $V = \frac{C_f}{P - C_v}$

### 3.3 Hoạch định công suất (dòng 862-950)

- **Công suất** (dòng 866-870): khả năng sản xuất tối đa trên đơn vị thời gian.
- **3 loại công suất** (dòng 872-873): thiết kế, hiệu quả, thực tế.
- **2 chỉ tiêu đánh giá** (dòng 881-894):
  - Mức độ hiệu quả (Efficiency) = Công suất thực tế / Công suất hiệu quả
  - Mức độ sử dụng (Utilization) = Công suất thực tế / Công suất thiết kế

---

## Chương 4 — Xác định địa điểm sản xuất của doanh nghiệp

### 4.1 Khái quát (dòng 954-1003)

- **Khái niệm** (dòng 958-961): nơi DN đặt cơ sở SXKD (nhà máy, xưởng, kho, trụ sở, cửa hàng...).
- **Vai trò** (dòng 965-976): ảnh hưởng lâu dài, giảm chi phí, tăng sản lượng, ổn định SXKD, tạo lợi thế cạnh tranh.
- **Quy trình 4 bước** (dòng 990-1001): xác định mục tiêu/tiêu chuẩn → phân tích yếu tố ảnh hưởng → xây dựng phương án → cân nhắc và quyết định.

### 4.2 Yếu tố ảnh hưởng (dòng 1007-1021)

- **Xác định vùng** (dòng 1011-1012): 3 nhóm — **tự nhiên, kinh tế, xã hội**.
- **Xác định vị trí** (dòng 1016-1021): diện tích & mở rộng, điện/năng lượng, cấp thoát nước, an toàn PCCC, an ninh trật tự, dịch vụ y tế, bảo vệ môi trường.

### 4.3 Phương pháp xác định địa điểm (dòng 1023-1162)

#### 4.3.1 Phương pháp đánh giá theo nhân tố (dòng 1025-1051)

6 bước: liệt kê nhân tố → xác định trọng số → xác định điểm số → nhân trọng số × điểm → tính tổng → chọn vùng/điểm có tổng điểm cao nhất.

#### 4.3.2 Phân tích điểm hòa vốn chi phí theo vùng (dòng 1053-1089)

- $TC_i = C_{fi} + C_{vi} \cdot Q$
- Vẽ đồ thị tổng chi phí các vùng, tìm điểm giao cắt, chọn vùng có tổng chi phí thấp nhất ứng với sản lượng dự kiến.

#### 4.3.3 Phương pháp tọa độ trung tâm (dòng 1091-1137)

$$X_t = \frac{\sum X_i Q_i}{\sum Q_i}, \quad Y_t = \frac{\sum Y_i Q_i}{\sum Q_i}$$

Trong đó $Q_i$ là khối lượng hàng hóa cần vận chuyển từ điểm trung tâm tới điểm $i$.

#### 4.3.4 Phương pháp vận tải (dòng 1139-1162)

Bài toán vận tải: nhiều nguồn cung → nhiều điểm cầu, tối ưu chi phí vận chuyển.

---

## Chương 5 — Bố trí mặt bằng sản xuất

### 5.1 Tổng quan (dòng 1167-1196)

- **Khái niệm** (dòng 1171-1172): tổ chức, sắp xếp, định dạng không gian máy móc, khu vực làm việc, bộ phận phục vụ SX.
- **6 nguyên tắc** (dòng 1182-1195):
  1. Tuân thủ quy trình công nghệ SX
  2. Đảm bảo khả năng mở rộng
  3. Đảm bảo an toàn cho SX và người lao động
  4. Tận dụng hợp lý không gian, diện tích
  5. Đảm bảo tính linh hoạt
  6. Tối ưu hóa dòng di chuyển NVL, bán thành phẩm, thành phẩm

### 5.2 Bố trí theo sản phẩm (dòng 1197-1327)

- **Khái niệm** (dòng 1201-1202): sắp xếp hoạt động theo dòng liên tục các công đoạn để hoàn thành 1 sản phẩm cụ thể (còn gọi là **flow-shop layout**).
- **7 bước cân bằng dây chuyền** (dòng 1211-1325):
  1. Liệt kê công việc
  2. Xác định thời gian từng công việc
  3. Xác định trình tự, vẽ sơ đồ
  4. Xác định thời gian chu kỳ (TCK) = Thời gian SX / Nhu cầu SX
  5. Xác định số nơi làm việc tối thiểu: $N_{min} = \frac{\sum t_i}{TCK}$
  6. Phân bổ công việc cho từng trạm
  7. Tính hiệu suất dây chuyền: $H = \frac{\sum t_i}{N_{tt} \cdot TCK_{tt}} \times 100\%$

### 5.3 Bố trí theo chức năng (dòng 1330-1440)

- **Khái niệm** (dòng 1334-1335): nhóm công việc tương tự thành bộ phận theo chức năng.
- **Phương pháp lưới Muther** (dòng 1339-1368): dùng ký hiệu A/E/I/O/U/X thể hiện mức độ quan hệ giữa các bộ phận.
- **Phương pháp tối thiểu hóa chi phí** (dòng 1369-1440): $TC = \sum_{i=1}^{n} \sum_{j=1}^{n} K \cdot Q_{ij} \cdot L_{ij}$

### 5.4 Bố trí cố định (dòng 1442-1447)

- Sản phẩm cố định 1 vị trí, máy móc/thiết bị/vật tư/lao động di chuyển tới. VD: công trình xây dựng, đóng tàu, lắp ráp máy bay.

### 5.5 Bố trí hỗn hợp (dòng 1449-1472)

- **Dạng tế bào** (cellular): nhóm thiết bị + người vào tổ/khoang cho nhóm chi tiết tương tự.
- **Theo nhóm**: gộp sản phẩm có đặc tính tương tự.
- **Linh hoạt (FMS)**: tự động hóa bằng máy tính, có thể tích hợp CAD/CAPP thành CIMS.

---

## Chương 6 — Hoạch định nhu cầu và tổ chức mua nguyên vật liệu

### 6.1 Hoạch định nhu cầu nguyên vật liệu (MRP) (dòng 1480-1687)

- **Khái niệm** (dòng 1484-1485): xác định nhu cầu và lịch trình cung ứng NVL/linh kiện cần thiết cho SX.
- **Phạm vi áp dụng** (dòng 1487-1492): có giá trị với công ty lắp ráp, ít giá trị với công ty chế tạo; áp dụng cho nhu cầu phụ thuộc, nhu cầu không ổn định/riêng lẻ.
- **6 lợi ích** (dòng 1497-1519): đáp ứng đầy đủ NVL, giảm dự trữ, giảm thời gian SX/cung ứng, tạo sự thoả mãn khách hàng, phối hợp chặt chẽ, tăng hiệu quả SXKD.

#### 6.1.2 3 yếu tố đầu vào (dòng 1523-1532)

1. **Lịch trình sản xuất tổng thể (MPS)** — Master Production Schedule
2. **Bảng kê vật liệu (BOM)** — Bill of Materials
3. **Hồ sơ dự trữ NVL** — Item master file

#### 6.1.2 3 yếu tố đầu ra (dòng 1534-1549)

1. **Phát lệnh đơn hàng** (mua NVL/chi tiết)
2. **Phát lệnh sản xuất** (sản xuất chi tiết/bộ phận)
3. **Các ghi chú điều chỉnh** (số lượng, thời gian)

#### 6.1.3 Phương pháp MRP (dòng 1590-1687)

- **Cấu trúc sản phẩm dạng cây** (dòng 1592-1662): cấp 0 = sản phẩm cuối, cấp 1 = bộ phận cấu thành, cấp 2 = chi tiết cấu thành bộ phận, ...
- **Công thức nhu cầu thực** (dòng 1664-1683):

$$Nhu\,cầu\,thực = Tổng\,nhu\,cầu - Dự\,trữ\,hiện\,có + Dự\,trữ\,bảo\,hiểm$$

### 6.2 Tổ chức mua nguyên vật liệu (dòng 1689-1786)

#### 6.2.1 Tìm kiếm & lựa chọn nhà cung cấp (dòng 1691-1726)

- **3 nguồn thông tin** (dòng 1699-1703): nội bộ DN, đại chúng, từ chính NCC.
- **3 tiêu chuẩn lựa chọn** (dòng 1715-1716): chất lượng, thời hạn giao hàng, giá thành.
- **2 phương pháp lựa chọn** (dòng 1719-1726): dựa vào kinh nghiệm, thang điểm.

#### 6.2.2 Thương lượng & đặt hàng (dòng 1728-1767)

- **Nội dung thương lượng** (dòng 1736-1756): số lượng/chất lượng/chủng loại, giá cả, phương thức thanh toán, thời hạn giao hàng, địa điểm giao hàng, hình thức kiểm tra.
- **2 hình thức đặt hàng** (dòng 1760-1767): hợp đồng mua bán (có tính pháp lý cao nhất), đơn đặt hàng.

#### 6.2.3 Giao nhận & thanh toán (dòng 1769-1774)

#### 6.2.4 Đánh giá kết quả mua (dòng 1776-1786)

- Tiêu chuẩn **định lượng** (số lượng, giá mua, giá trị mua vào) + **định tính** (mức độ đáp ứng, hài lòng khách hàng, tính chủ động).

---

## Chương 7 — Lập lịch trình sản xuất

### 7.1 Khái quát (dòng 1794-1844)

- **Khái niệm** (dòng 1798-1799): thời gian biểu thực thi hoạt động, sử dụng nguồn lực, phân bổ cơ sở vật chất.
- **Mục tiêu tổng quát** (dòng 1803-1805): hoàn thành đúng hạn, đảm bảo thời gian giao hàng, sử dụng tối đa nguồn lực.
- **4 mục tiêu cụ thể** (dòng 1809-1824):
  1. Tối thiểu hóa chậm trễ
  2. Tối thiểu hóa thời gian hoàn thành
  3. Tối ưu hóa sử dụng lao động/máy móc
  4. Tối thiểu hóa hàng tồn kho
- **2 cách lập lịch** (dòng 1828-1833): **Forward Schedule** (tiến tới) và **Backward Schedule** (lùi lại).

### 7.2 Sắp xếp công việc trên 1 quy trình (dòng 1850-1874)

**5 phương pháp sắp xếp thứ tự ưu tiên** (dòng 1854-1867):

| Phương pháp | Tiêu chí |
|---|---|
| **FCFS** (First Come First Served) | Đến trước làm trước |
| **EDD** (Earliest Due Date) | Thời hạn hoàn thành sớm nhất |
| **SLACK** | Thời gian dự trữ nhỏ nhất |
| **SPT** (Shortest Processing Time) | Thời gian thực hiện ngắn nhất |
| **LPT** (Longest Processing Time) | Thời gian thực hiện dài nhất |

- **Biểu đồ Gantt** (dòng 1870-1874): công cụ quản lý dự án, hiển thị đầu mục nhiệm vụ, mốc thời gian, tiến độ.

### 7.3 Sắp xếp trên 2 quy trình — Phương pháp Johnson (dòng 1876-1907)

**4 bước** (dòng 1882-1896):
1. Liệt kê công việc + thời gian trên mỗi quy trình
2. Tìm thời gian ngắn nhất + công việc tương ứng
3. Nếu thời gian ngắn nhất thuộc quy trình 1 → thực hiện trước; thuộc quy trình 2 → thực hiện sau cùng. Nếu bằng nhau → ưu tiên máy 1.
4. Lặp lại bước 2-3 cho tới khi sắp xếp xong.

**Điều kiện mở rộng cho 3 quy trình** (dòng 1898-1907): min(M1) ≥ max(M2) và min(M3) ≥ max(M2).

### 7.4 Sắp xếp trên nhiều quy trình (dòng 1909-1954)

- **n công việc trên m quy trình** (dòng 1915-1933): 4 bước — lập bảng thời gian → lập sơ đồ & phương trình thời gian chờ → xác định phương án & tính T → chọn Tmin.
- **Thuật toán Hungarian** (dòng 1935-1954): phân bổ tối ưu n công việc vào n quy trình.

---

## Chương 8 — Quản trị dự trữ

### 8.1 Tổng quan (dòng 1962-2029)

- **Khái niệm dự trữ** (dòng 1966-1967): hàng hóa chờ đưa vào sử dụng trong tương lai (NVL, bán thành phẩm, dụng cụ phụ tùng, thành phẩm).
- **Vai trò** (dòng 1971-1978): liên kết các khâu SX, đáp ứng kịp thời nhu cầu, ổn định SX, khắc phục sai sót dự báo.
- **4 loại hàng dự trữ** (dòng 1982-1993): NVL/bộ phận cấu thành, sản phẩm dở dang, thành phẩm, hàng khác phục vụ SX.
- **3 loại chi phí dự trữ** (dòng 1999-2007):
  1. **Chi phí đặt hàng** (Ordering Cost)
  2. **Chi phí lưu kho/tồn trữ** (Holding Cost)
  3. **Chi phí do thiếu hàng** (Shortage Cost)
- **2 mục tiêu** (dòng 2015-2029): **an toàn** (tránh gián đoạn) và **tài chính** (giảm chi phí) — có vẻ trái ngược nhau.

### 8.2 Quản trị dự trữ hiện vật (dòng 2031-2066)

- **3 loại kho bãi** (dòng 2038-2049): phục vụ thu mua/tiếp nhận, trung chuyển, dự trữ.
- **4 hoạt động quản lý** (dòng 2066): nhập kho, sắp xếp hàng hóa, xuất kho, kiểm kê định kỳ.

### 8.3 Quản trị kế toán dự trữ (dòng 2068-2115)

- **3 phương pháp tính giá**:
  1. **Giá mua thực tế** (dòng 2070-2074): chính xác nhưng khó thực hiện.
  2. **Giá mua bình quân gia quyền** (dòng 2080-2107): dễ thực hiện, giá trị gần đúng.
  3. **Theo lô** (dòng 2109-2115): gồm **FIFO** (nhập trước xuất trước) và **LIFO** (nhập sau xuất trước).

### 8.4 Quản trị kinh tế dự trữ (dòng 2117-2170)

- **2 hệ thống đặt hàng** (dòng 2121-2125):
  1. **Hệ thống lượng đặt hàng cố định** (EOQ)
  2. **Hệ thống thời gian đặt hàng cố định** (tái tạo định kỳ)
- **Kỹ thuật phân tích ABC** (dòng 2127-2151) — nguyên lý Pareto:

| Nhóm | Tỷ trọng giá trị | Tỷ trọng chủng loại |
|---|---|---|
| **A** | 70-80% | ~15% |
| **B** | 15-20% | ~30% |
| **C** | ~5% | 55-60% |

- **Mô hình EOQ** (dòng 2153-2159): lượng đặt hàng kinh tế, cân bằng chi phí đặt hàng và chi phí lưu kho.
- **Mô hình POQ** (dòng 2161-2170): lượng đặt hàng sản xuất — hàng được tiếp nhận/tự SX dần dần trong thời gian đơn hàng (khác EOQ ở chỗ nhận ngay 1 lần).

### 8.5 Dự trữ bảo hiểm (dòng 2172-2210)

- **Khái niệm** (dòng 2176-2177): công cụ tránh rủi ro tài chính cho nhu cầu dự báo không chính xác.
- **4 nhân tố ảnh hưởng** (dòng 2185-2198): chi phí gây thiệt hại khi cạn dự trữ, chi phí bảo quản, mức độ dao động nhu cầu, số tình thế gây rủi ro.
- **3 phương pháp xác định** (dòng 2206-2210): trực giác, chính sách phục vụ, cực tiểu chi phí kỳ vọng.

---

## Chương 9 — Quản lý chất lượng trong sản xuất

### 9.1 Tổng quan (dòng 2218-2246)

- **Khái niệm chất lượng** (dòng 2222-2225): "sự tuyệt hảo" hay "tập hợp các đặc tính đáp ứng yêu cầu".
- **4 loại chi phí chất lượng** (dòng 2229-2238):
  1. **Phòng ngừa** (Prevention): nghiên cứu thị trường, lập tiêu chí kỹ thuật, đào tạo...
  2. **Đánh giá** (Appraisal): kiểm tra, thử nghiệm sản phẩm.
  3. **Sai hỏng bên trong** (Internal failure): lãng phí trong quá trình SX.
  4. **Sai hỏng bên ngoài** (External failure): bảo hành, mất uy tín.
- **Quản lý chất lượng** (dòng 2242-2246): theo ISO 9000 — "các hoạt động có phối hợp để định hướng và kiểm soát một tổ chức về chất lượng".
- **3 hoạt động cơ bản** (dòng 2245-2246): **đảm bảo chất lượng, kiểm soát chất lượng, cải tiến chất lượng**.

### 9.2 Hệ thống đảm bảo chất lượng (dòng 2248-2272)

- **Bộ tiêu chuẩn** (dòng 2252-2254): ISO 9000 (phổ biến nhất), ISO 14000, HACCP, SA 8000, GMP, QS 9000.
- **4 nguyên lý** (dòng 2258-2260):
  1. Hệ thống quản lý chất lượng quyết định chất lượng SP
  2. Quản lý theo quá trình
  3. Phòng ngừa hơn khắc phục
  4. Làm đúng ngay từ đầu
- **Quy trình áp dụng** (dòng 2264-2272): hoạch định → thực hiện → kiểm soát và cải tiến.

### 9.3 Đánh giá chất lượng sản phẩm (dòng 2274-2319)

- **Khái niệm** (dòng 2278-2283): theo TCVN ISO 9000:2000 — sự xem xét độc lập, có hệ thống để xác định mức độ đáp ứng các quy định.
- **3 loại hình đánh giá** (dòng 2310-2311): nội bộ, bên thứ hai, bên thứ ba.
- **Quy trình** (dòng 2315-2319): lập kế hoạch → thực thi → báo cáo & khắc phục.

### 9.4 Các công cụ kiểm soát chất lượng (dòng 2321-2602)

| Công cụ | Mục đích | Dòng |
|---|---|---|
| **Phiếu kiểm tra** (Check Sheet) | Ghi nhận dữ liệu về kết quả hoạt động lặp lại | 2323-2344 |
| **Lưu đồ** (Flow chart) | Sơ đồ tiến trình logic của quá trình | 2346-2349 |
| **Biểu đồ nhân quả** (Ishikawa/xương cá) | Phân tích nguyên nhân theo 5M: Men, Material, Machine, Method, Measurement | 2351-2377 |
| **Biểu đồ Pareto** | Sắp xếp nguyên nhân theo tỷ lệ ảnh hưởng (80/20) | 2379-2437 |
| **Biểu đồ phân tán** (Scatter) | Thể hiện quan hệ giữa 2 đại lượng | 2439-2518 |
| **Biểu đồ kiểm soát** (Control chart) | Đánh giá quá trình SX có ở trạng thái kiểm soát không | 2520-2602 |

---

## Bảng chọn phương pháp nhanh

| Bài toán | Phương pháp/công cụ | Lưu ý |
|---|---|---|
| Ít dữ liệu, biến động cấu trúc | Delphi, chuyên gia, nghiên cứu thị trường | Kiểm soát thiên lệch |
| Dữ liệu ổn định quanh mức | Bình quân di động/san bằng mũ | Chọn số kỳ hoặc hệ số phù hợp |
| Có xu hướng rõ | Xu hướng tuyến tính | Kiểm tra sai số |
| Chọn quá trình | Dự án/đơn chiếc/lô/hàng loạt/liên tục | Theo sản lượng và tiêu chuẩn hóa |
| Chọn địa điểm nhiều tiêu chí | Chấm điểm có trọng số | Trọng số/điểm phải nhất quán |
| So sánh chi phí địa điểm | Phân tích hòa vốn | Phân biệt chi phí cố định/biến đổi |
| Bố trí dây chuyền | Cân bằng dây chuyền | Xét quan hệ trước–sau và chu kỳ |
| Nhu cầu vật liệu phụ thuộc | MRP | Cần MPS, BOM, tồn kho chính xác |
| Nhiều việc trên hai máy | Johnson | Hai máy cùng thứ tự |
| Phân công n việc–n nguồn lực | Hungarian | Ma trận chi phí/thời gian xác định |
| Tồn kho độc lập, nhận một lần | EOQ | Kiểm tra giả định mô hình |
| Tự sản xuất/nhận dần | POQ | Tốc độ sản xuất lớn hơn nhu cầu |
| Tìm nguyên nhân chất lượng | Xương cá + Pareto | Xác định rồi ưu tiên nguyên nhân |
| Theo dõi ổn định quá trình | Biểu đồ kiểm soát | Phân biệt biến động thường/đặc biệt |

## Phiếu công thức ôn nhanh

| Nội dung | Công thức/quan hệ |
|---|---|
| Sai số kỳ $t$ | $e_t = D_t - F_t$ |
| MAD | $MAD = \frac{\sum |e_t|}{n}$ |
| MSE | $MSE = \frac{\sum e_t^2}{n}$ |
| MAPE | $MAPE = \frac{100}{n}\sum\left|\frac{e_t}{D_t}\right|$ |
| Tín hiệu theo dõi | $TS = \frac{\sum e_t}{MAD}$ |
| Hiệu quả công suất | Công suất thực tế / công suất hiệu quả |
| Mức sử dụng | Công suất thực tế / công suất thiết kế |
| Tọa độ trọng tâm | $X=\frac{\sum X_iQ_i}{\sum Q_i}$, $Y=\frac{\sum Y_iQ_i}{\sum Q_i}$ |
| Nhu cầu thực MRP | Tổng nhu cầu − dự trữ hiện có + dự trữ bảo hiểm |

## Tờ ôn tập 60 giây

1. Sản xuất biến **đầu vào → quá trình → đầu ra**, có phản hồi.
2. Dự báo luôn có sai số; theo dõi bằng MAD/MSE/MAPE/TS.
3. Sản lượng và tiêu chuẩn hóa càng cao, quá trình thường càng liên tục/chuyên môn hóa.
4. Thông thường: công suất thiết kế ≥ công suất hiệu quả ≥ sản lượng thực tế.
5. Địa điểm quyết định “ở đâu”; mặt bằng quyết định “xếp thế nào”.
6. MRP trả lời **cần gì – bao nhiêu – khi nào** từ MPS, BOM và tồn kho.
7. Lập lịch tối ưu thứ tự; tồn kho cân bằng phục vụ với chi phí.
8. Chất lượng được phòng ngừa trong quá trình, không chỉ kiểm tra ở cuối.

## Câu hỏi ôn tập cuối chương

> File `Quản trị sản xuất.md` chứa 5 câu hỏi ôn tập cho mỗi chương (tổng 45 câu × 9 chương). Mỗi chương có 5 câu tự luận ngắn — solver có thể tham khảo để tạo bài tập mở rộng.

---

## Ghi chú cho solver

1. **19 cờ `[VERIFY_OCR]`** trong file MD gốc — chủ yếu là cặp **chỉ/chí** (tiêu chí), **lô/lỗ** (lô hàng), **mã/mả** (mẫu mã), **sản/sàn** (sản xuất). Khi gặp các từ này trong câu hỏi, nên đối chiếu PDF gốc nếu nghi ngờ.
2. **Công thức toán** trong bài giảng chính được trích dưới dạng ảnh PNG trong `assets/TXCEMG4211_QTSX_Baigiangtext/page_XXX_eq_YY.png`. Solver có thể tham chiếu số trang + số công thức.
3. **Câu hỏi có hình ảnh** trong đề (image1, image17...) — không thể giải chính xác nếu không thấy hình. Cần hỏi user cung cấp hình hoặc bỏ qua.
4. **Đề bài tập** ở `exercises/md/Quản trị sản xuất ( Luyện tập trắc nhiệm).md` có **~140 câu trắc nghiệm × 7 chương** (chỉ có 7 chương trong đề, không phải 9 — Chương 8 và 9 không có trong đề).
