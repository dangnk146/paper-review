# Quy định Cấu trúc Review, Bộ tiêu chí Soi chiếu & Thang điểm Đánh giá Deep Learning

Tài liệu này quy định rõ ràng **cấu trúc từng phần của một bản review hoàn chỉnh**, **quy trình soi chiếu 4 góc nhìn Deep Learning**, **thang điểm chi tiết từng bậc (chống lạm phát điểm theo `AgentReview`)** và **tiêu chí phân định rạch ròi giữa `Accept`, `Minor Revision`, `Major Revision`, `Reject` cũng như `Major Comment` và `Minor Comment`**.

---

## 0. Quy định Cấu trúc Chuẩn của Một Bản Review (`index.html`)

Một bản phân tích và phản biện hoàn chỉnh bắt buộc gồm **3 phần nối tiếp** có vai trò riêng biệt và liên kết chéo:

### 0.1. Phần 0 — Chuẩn bị & Giải mã Bản chất Paper (Bố cục 2 cột đồng bộ highlight)
Mục đích: Giúp người đọc (kể cả **người không làm cùng chuyên đề hẹp**) nắm trọn bản chất khoa học, thực chất của khoảng trống nghiên cứu và vị thế SOTA của bài báo trong 2–3 phút trước khi đi vào phản biện chi tiết.
- **Cột 1 (Trích dẫn nguyên văn căn cứ)**: Các đoạn trích ngắn nguyên văn tiếng Anh từ Abstract, Introduction, Methodology và bảng Results/SOTA, gắn thẻ `<mark data-p0id="P0-1">` đến `<mark data-p0id="P0-4">` đúng câu chữ làm cơ sở suy luận.
- **Cột 2 (Giải mã 4 khối ngắn gọn bằng `/vietnamese-academic-writing`)**:
  1. `P0-1` — **Bản chất bài toán**: Bài báo đang giải quyết vấn đề thực tiễn/kỹ thuật gì, đầu vào là gì, đầu ra là gì và tại sao bài toán này khó?
  2. `P0-2` — **Research Gap & Kiểm chứng tính xác thực của Gap**: Tác giả tuyên bố khoảng trống nghiên cứu nào? Đối chiếu với bối cảnh hiện tại, Gap đó **có thực sự tồn tại không**, hay đã có cách giải chuẩn hơn, và phương pháp của tác giả có thực sự đánh trúng Gap đó không?
  3. `P0-3` — **Cơ chế giải quyết cốt lõi**: Tóm lược trực quan cách mô hình hoạt động (2–4 câu dễ hiểu) và chỉ rõ phần nào là ý tưởng mới, phần nào là ghép nối có sẵn.
  4. `P0-4` — **Con số trọng tâm & Đối chiếu SOTA**: Các con số hiệu năng chính (dataset, thước đo, kích thước mô hình), so sánh thẳng thắn với các mô hình SOTA cùng miền để thấy bài báo mạnh thực sự ở đâu và yếu/cần thận trọng ở đâu.

### 0.2. Phần A — Ma trận Soi chiếu Pháp y 3 cột đồng bộ
- **Cột 1 (Nội dung Paper — Nguyên văn tiếng Anh)**: Toàn văn bài báo chia theo từng mục thu gọn được, hiển thị công thức KaTeX, bảng số liệu và khung mô tả hình ảnh sau soi trực quan; highlight `<mark id="hl-Q{n}" data-qid="Q{n}">` đúng câu chữ gốc theo màu mức độ (`major` đỏ, `minor` vàng, `question` xanh lam).
- **Cột 2 (Câu hỏi "Tại sao?" & Phản biện chuyên sâu)**: Mỗi thẻ `Q{n}` đặt câu hỏi đào sâu vào bản chất/lỗ hổng ngay tại đoạn highlight tương ứng và phân tích cơ chế/số liệu liên quan.
- **Cột 3 (Đánh giá khả năng trả lời & Hướng giải quyết/Mở rộng)**: Gắn 1 trong 3 nhãn trạng thái (`answered` | `insufficient` | `extension`) và bắt buộc tách 3 tiểu mục: *(1) Đánh giá dựa trên paper hiện tại*, *(2) Việc bài báo cần làm để giải quyết*, *(3) Hướng mở rộng nghiên cứu mới (nếu có)*.

### 0.3. Phần B — Báo cáo Phản biện Học thuật (Chuẩn mẫu Word nộp tạp chí + Khung Thẩm định Area Chair)
Gồm hai khối phân tách rõ ràng (song hành 1-1 giữa `REVIEW VIE` và `REVIEW EN`):

1. **Khối Trang Review Chuẩn Word (`.word-page` — Dùng để nộp/in/copy thẳng sang Word)**:
   - *Header trang*: Tên tạp chí (in nghiêng bên trái) và Ngày phản biện `DD/MM/YYYY` (bên phải).
   - *Tiêu đề chính*: **`REVIEW VIE`** (bản EN: **`REVIEW`**) in đậm màu đỏ (`#c00000`) căn giữa, ngay dưới là `Tên đầy đủ bài báo` căn giữa.
   - **`Tóm tắt bài báo`** (xanh dương đậm `#1f4e79`): (a) Đoạn tóm tắt bài toán & phương pháp; (b) `Tập dữ liệu thực nghiệm:` mô tả tập dữ liệu & phân chia; (c) **`Kết quả`** nêu số liệu chính.
   - **`Đánh giá Tổng quan`** (xanh dương đậm): 4 gạch đầu dòng chuẩn (`Tính mới & đóng góp:`, `Phương pháp luận:`, `Tính Minh bạch & Tái tạo:`, `Chất lượng Trình bày:`).
   - **`Major Comments`** (xanh dương đậm): Mỗi nhận xét đặt tiêu đề màu đỏ đậm **`Comment X - <Tiêu đề>`** (kèm nút nhảy chéo về Phần A, ẩn khi in/copy), cấu trúc bắt buộc 3 dòng có $\ge 2$ luận cứ cụ thể: **`Vấn đề:`**, **`Phân tích:`**, **`Yêu cầu chỉnh sửa:`**.
   - **`Minor Comments`** (xanh dương đậm): Mỗi mục đặt tiêu đề đen đậm **`#X - <Tiêu đề>`**, ghi rõ `Trong mục ...` và `Chú thích hoặc mô tả thêm`.
   - *Chân trang căn giữa*: `Xin cảm ơn!` và dòng `------------------- Hết -------------------` (bản EN: `Thank you!` / `------------------- End -------------------`).

2. **Khối Thẩm định Nội bộ & Area Chair (`.dashboard-card` — Phía trên và dưới trang Word, tự ẩn khi in)**:
   - *Bảng điểm định lượng theo sắc thái màu (Traffic-Light)*: 4 trụ cột (`1–4`), `Overall Score (1–10)`, `Confidence (1–5)`, `Recommendation` (`lvl-critical` đỏ, `lvl-major` cam, `lvl-good` xanh lam, `lvl-strong` xanh lá).
   - *Tổng hợp Area Chair & Khả năng khắc phục (`Rebuttal Feasibility`)*: Đối chiếu Lý do Chấp nhận vs Lý do Cản trở và nêu rõ căn cứ chọn `Accept / Minor Revision / Major Revision / Reject`.
   - *Checklist Phản hồi theo từng phần (5 mục)* và *Giới hạn kiểm tra (`What I could not check`)*.

---

## 1. Khung Soi chiếu Pháp y 4 Góc nhìn Deep Learning

### Lăng kính 1: Kiến trúc, Toán học & Tính nhất quán Sơ đồ
- Đối chiếu 3 chiều (`Text` $\leftrightarrow$ `Equations` $\leftrightarrow$ `Diagrams`): mọi vector điều kiện, hằng số, nhánh cộng dư, thứ tự lớp và kích thước nhân tích chập phải khớp 100%.
- Kiểm tra chiều tensor (tensor shape) và ràng buộc toán học (ví dụ: không cộng dư sau Softmax làm phá vỡ tổng xác suất; công thức hàm suy hao phải hợp lệ khi vắng mặt một lớp hiếm).
- Phân biệt thuật toán thực tế với tên gọi (tránh gọi Linear Attention là Selective Scan Mamba, hoặc minh họa 2D cho mạng 3D).
- Kiểm tra tính mới của thiết kế so với việc kế thừa chưa trích dẫn các kiến trúc nền tảng.

### Lăng kính 2: Dữ liệu, Thống kê, Rò rỉ & Kiểm toán Số học
- Kiểm tra rò rỉ dữ liệu (`data leakage`) và ngụy lặp thống kê (`pseudoreplication`): bắt buộc tách tập và kiểm định thống kê ở cấp độ đối tượng/bệnh nhân, không chia ở cấp độ lát cắt hay mẩu ảnh.
- Kiểm tra tính hợp lệ vật lý của thước đo sau tiền xử lý (ví dụ: co giãn bất đẳng hướng XY nhưng cắt trục Z ảnh hưởng thế nào đến `HD95 (mm)`).
- **Kiểm toán số học bắt buộc**: tự tính lại trung bình các fold, trung bình các lớp, tổng hàng/cột ma trận nhầm lẫn, độ chênh số tham số và tốc độ suy luận toàn bộ panel/khối.
- Kiểm tra nhiễu biến trong Ablation Study (đổi đồng thời kiến trúc và hàm suy hao/lịch trình huấn luyện) và tính công bằng khi đối chứng baselines (tránh baselines tái cài đặt thấp bất thường hoặc chép số khác phép chia).

### Lăng kính 3: Tính mới, Tuyên bố quá mức & Toàn vẹn Trích dẫn
- Kiểm chứng khoảng trống nghiên cứu (Gap Reality Check) và đối chiếu trực tiếp mọi tuyên bố ở Abstract/Conclusion với bảng số liệu thực nghiệm.
- Kiểm tra tuyên bố "lightweight" (không chỉ nhìn số tham số mà phải đòi hỏi FLOPs, độ trễ suy luận và bộ nhớ VRAM, nhất là với tích chập 3D ở độ phân giải gốc).
- Kiểm tra tuyên bố "significantly outperforms" (bắt buộc phải có kiểm định thống kê $p$-value, không dùng từ "significant" theo cảm tính).
- Xác minh trích dẫn qua web: phát hiện thiếu trích dẫn công trình gốc, trích dẫn sai lĩnh vực, trùng lặp tài liệu tham khảo, sai năm hoặc chép nhầm số liệu SOTA.

### Lăng kính 4: Tính minh bạch trên văn bản & Trình bày
- Kiểm tra mức độ tái tạo trên văn bản: số lượng mẫu từng tập, tiêu chí loại trừ, siêu tham số (optimizer, LR, lịch trình LR, weight decay, dropout, số nhóm normalization, tỷ số nén attention, random seed), thống nhất nguồn dữ liệu/đạo đức và tình trạng công bố mã nguồn.
- **Bắt buộc Kiểm toán Trực quan Từng Hình vẽ (`Visual Figure-by-Figure Audit`)**: Trích xuất toàn bộ `Figure 1..N` từ PDF vào `assets/figures/` để nhúng vào Cột 1 Phần A và kiểm tra từng hình theo 5 điểm:
  1. *Khớp lời văn & công thức*: Thứ tự khối, hướng mũi tên, nhánh điều kiện/cộng dư và kích thước nhân trên sơ đồ có khớp văn bản và phương trình không?
  2. *Đúng chiều dữ liệu (2D vs 3D)*: Bài báo 3D có vô tình dùng hình minh họa tensor 2D hoặc lưới nhân 2D không?
  3. *Hợp lệ toán học & thống kê trên hình*: Phép cộng dư có đặt sau Softmax không? Ma trận nhầm lẫn có bị chuẩn hóa ngược theo cột không? Biểu đồ hộp/bar có lỗi tỷ lệ trục không?
  4. *Đủ nhãn đọc hiểu*: Có đầy đủ chú giải màu (color legend), thanh màu (colorbar), nhãn trục kèm đơn vị, mã ca bệnh và chỉ số từng ca không?
  5. *Chống chọn lọc thiên lệch*: Hình trực quan kết quả có lặp bảng thừa hoặc chỉ chọn vài lát cắt đẹp mà bỏ qua ca thất bại (`failure cases`) không?

---

## 2. Khung 5 Lý do Chấp nhận & 7 Lý do Từ chối (từ `AgentReview`)

Dùng danh mục chuẩn hóa này để đảm bảo phần tổng hợp Area Chair không bỏ sót khía cạnh đánh giá quan trọng nào:

| 5 Nhóm Lý do Chấp nhận (Acceptance Drivers) | 7 Nhóm Lý do Từ chối / Sửa lớn (Rejection & Revision Drivers) |
|---|---|
| **A1. Tính mới & Sáng tạo**: Đề xuất phương pháp, cơ chế hoặc góc nhìn mới có cơ sở. | **R1. Thiếu tính mới**: Ghép nối cơ học các mô-đun sẵn có, không tạo khác biệt rõ rệt. |
| **A2. Tầm quan trọng & Giá trị ứng dụng**: Giải quyết bài toán có ý nghĩa thực tiễn hoặc lâm sàng cao. | **R2. Nền tảng lý thuyết/toán học yếu**: Công thức sai, thiếu chứng minh ổn định hoặc mâu thuẫn cơ chế. |
| **A3. Chặt chẽ Thực nghiệm & Lý thuyết**: Kiểm chứng thuyết phục, đối chứng công bằng, ablation đầy đủ. | **R3. Thực nghiệm không đủ thuyết phục**: Rò rỉ dữ liệu, nhiễu biến ablation, thiếu baselines mạnh hoặc sai số học. |
| **A4. Trình bày rõ ràng & Động cơ thuyết phục**: Đặt vấn đề sắc nét, lập luận mạch lạc, số liệu nhất quán. | **R4. Hạn chế khả năng mở rộng & Chi phí tính toán**: Không báo cáo FLOPs/độ trễ/bộ nhớ hoặc kém khả thi thực tế. |
| **A5. Tiềm năng mở rộng nghiên cứu**: Mở ra hướng phát triển hoặc bài toán kế tiếp rõ rệt. | **R5. Thảo luận hạn chế hời hợt**: Không phân tích ca thất bại, không đánh giá độ nhạy tham số hay OOD. |
| | **R6. Lỗi trình bày & Hình/Bảng**: Văn bản mâu thuẫn sơ đồ, hình thiếu chú giải, khó tái tạo. |
| | **R7. Thiếu đối chiếu nghiên cứu liên quan**: Bỏ sót công trình nền tảng, chép sai số liệu SOTA. |

---

## 3. Thang Điểm Chi tiết từng Bậc & Quy tắc Chống Lạm phát Điểm

### 3.1. Chấm điểm 4 Trụ cột (Thang 1–4)

| Điểm | Tính mới & Đóng góp | Tính chặt chẽ Phương pháp luận | Tính minh bạch & Tái tạo trên văn bản | Chất lượng Trình bày |
|---|---|---|---|---|
| **1 (Kém / Poor)** | Sao chép hoặc ghép nối rời rạc, không có đóng góp rõ rệt. | Rò rỉ dữ liệu nghiêm trọng, sai toán/số học làm sụp đổ hoàn toàn kết luận chính. | Thiếu hầu hết thông tin kiến trúc, dữ liệu và siêu tham số; không thể dựng lại. | Rối rắm, nhiều mâu thuẫn nghiêm trọng giữa chữ–công thức–hình–bảng. |
| **2 (Trung bình / Fair)** | Cải tiến gia tăng nhỏ (incremental), chưa tách biệt được đóng góp thực sự của mô-đun mới. | Có từ 2 lỗi Major trở lên về thực nghiệm, số học, công thức hoặc đối chứng cần sửa đáng kể. | Mô tả được khung chính nhưng thiếu nhiều siêu tham số, quy mô mẫu/phép chia tập hoặc mã nguồn. | Đọc hiểu được mạch chính nhưng còn mâu thuẫn sơ đồ–lời văn, lỗi trích dẫn hoặc hình thiếu chú giải. |
| **3 (Khá tốt / Good)** | Ý tưởng hoặc tích hợp có giá trị rõ rệt, giải quyết trúng một nút thắt thực tế. | Thiết kế thực nghiệm vững chắc, kiểm định đầy đủ, chỉ còn lỗi nhỏ không đảo ngược kết luận. | Đầy đủ kiến trúc, siêu tham số, phép chia tập và quy trình huấn luyện rõ ràng. | Mạch lạc, bảng biểu và hình vẽ rõ ràng, chỉ còn lỗi hình thức nhỏ. |
| **4 (Xuất sắc / Excellent)** | Đột phá về phương pháp hoặc phát hiện thực nghiệm có tác động rộng. | Thực nghiệm mẫu mực trên nhiều dataset/OOD, thống kê chặt chẽ, ablation toàn diện. | Minh bạch toàn bộ công thức, cấu hình, nhiều seed và tài nguyên tái tạo đầy đủ. | Trình bày chuẩn mực cao, trực quan sắc nét, đối chiếu tài liệu toàn diện. |

### 3.2. Điểm Tổng thể (`Overall Score: 1–10`) có Kiểm soát Lạm phát Điểm (`AgentReview`)

> **Quy tắc chống lạm phát điểm (Score Control)**: Không chấm `Overall >= 7/10` trước vòng chỉnh sửa nếu bản thảo còn bất kỳ lỗi Major chưa giải quyết hoặc chưa chứng minh được tính mới và độ chặt chẽ thực nghiệm vượt trội. Đa số bản thảo nộp lần đầu có lỗi thực nghiệm rơi vào khoảng `3–6/10`.

| Điểm | Nhãn tương ứng | Mô tả chuẩn hành vi (Behavioral Anchor) |
|---|---|---|
| **9–10** | **Strong Accept** | Thuộc nhóm xuất sắc (top 2%–5%). Không có lỗi Major, phương pháp mới mẻ thuyết phục, thực nghiệm và thống kê hoàn chỉnh, tác động rõ rệt lên lĩnh vực. |
| **8** | **Accept** | Thuộc nhóm top 10%. Hầu hết luận điểm đều có chứng cứ định lượng chắc chắn, phương pháp có tính mới và khả năng tổng quát hóa tốt; chỉ cần chỉnh sửa nhỏ không thiết yếu. |
| **7** | **Minor Revision / Weak Accept** | Nền tảng phương pháp và thực nghiệm vững vàng, các kết luận chính đều đứng vững; chỉ còn một vài điểm cần làm rõ, bổ sung giải thích nhỏ hoặc sửa hình thức. |
| **6** | **Major Revision (mức nhẹ) / Borderline Accept** | Luận điểm chính có chứng cứ tương đối ổn nhưng tính mới mức trung bình hoặc còn 1–2 lỗ hổng thực nghiệm/ablation/trình bày cần bổ sung để đủ chuẩn tạp chí Q1. |
| **5** | **Major Revision (mức trung bình) / Borderline Reject** | Ý tưởng có giá trị thực tiễn nhưng một số tuyên bố chính chưa được hậu thuẫn đủ; tồn tại nhiều vấn đề kỹ thuật/phương pháp luận rõ rệt cần chạy bổ sung thực nghiệm đáng kể. |
| **4** | **Major Revision (mức nặng) / Weak Reject** | Nhiều lỗi cốt lõi về toán học, số học, sơ đồ hoặc thiết kế đối chứng khiến kết quả hiện tại chưa đủ tin cậy, nhưng tiền đề bài toán và khung phương pháp vẫn có khả năng cứu chữa nếu tác giả làm lại thực nghiệm bài bản. |
| **3** | **Reject** | Đóng góp quá mờ nhạt hoặc lỗi phương pháp luận nghiêm trọng (như rò rỉ dữ liệu lan rộng, thiếu hoàn toàn tính mới) khiến việc chỉnh sửa một vòng không thể khắc phục. |
| **1–2** | **Strong Reject** | Sai lầm nền tảng không thể cứu chữa, vi phạm đạo đức/dữ liệu nghiêm trọng, hoặc không đáp ứng chuẩn tối thiểu của nghiên cứu khoa học. |

### 3.3. Độ tin cậy của Phản biện (`Confidence: 1–5`)
- **5**: Đã đọc kỹ toàn bài, soi trực quan mọi hình vẽ và tự kiểm tra lại toàn bộ phương trình, bảng số liệu, phép tính số học và ngữ cảnh SOTA.
- **4**: Tin cậy cao, đã kiểm tra đầy đủ chi tiết chính, rất ít khả năng bỏ sót.
- **3**: Khá tin cậy, còn một số chi tiết chuyên ngành hẹp hoặc phụ lục ngoài bản thảo chưa xác minh được.
- **2**: Tin cậy trung bình do bản thảo thiếu nhiều thông tin nền.
- **1**: Đánh giá sơ bộ do thiếu dữ liệu hoặc ngoài phạm vi thông tin trong bài.

---

## 4. Phân định Rạch ròi: Thế nào là `Major Revision`, `Minor Revision`, `Accept`, `Reject`?

### 4.1. Phân biệt `Major Comment` và `Minor Comment`

| Tiêu chí | **Major Comment (Nhận xét Cốt lõi)** | **Minor Comment (Nhận xét Hình thức)** |
|---|---|---|
| **Tác động tới kết luận khoa học** | Trực tiếp ảnh hưởng đến tính đúng đắn của kết quả, độ tin cậy thống kê, khả năng đối chứng công bằng hoặc tính hợp lệ của phương pháp. | Không làm thay đổi hay đảo ngược kết luận chính, chủ yếu ảnh hưởng tới độ rõ ràng, tính chuẩn xác thư mục và trải nghiệm đọc. |
| **Khối lượng xử lý của tác giả** | Thường đòi hỏi **chạy lại thực nghiệm**, bổ sung ablation/baselines, tính lại số liệu/kiểm định thống kê, sửa công thức toán học cốt lõi hoặc vẽ lại sơ đồ sai bản chất. | Chỉ cần biên tập câu chữ, sửa lỗi chính tả/đánh số hình bảng, bổ sung chú giải màu, chỉnh năm xuất bản hoặc thêm trích dẫn nền tảng còn thiếu. |
| **Ví dụ điển hình trong Deep Learning** | Rò rỉ dữ liệu mức bệnh nhân; ngụy lặp thống kê; sai phép tính trung bình 5-fold; công thức hàm suy hao sai/chia cho 0; cộng dư sau Softmax; sai đơn vị vật lý `HD95 (mm)`; nhiễu biến hàm suy hao trong ablation; thiếu FLOPs khi tuyên bố lightweight; mâu thuẫn Abstract với bảng kết quả. | Nhầm số thứ tự `Fig. 4` thành `Fig. 7`; dùng hình 2D minh họa tensor 3D; lặp dòng siêu tham số trong bảng cấu hình; thiếu trích dẫn gốc U-Net/ECA-Net; lệch năm xuất bản giữa bảng và References; hình kết quả thiếu color legend. |

### 4.2. Ma trận Quyết định Biên tập (Editorial Decision Rules)

Dùng bảng tiêu chí dưới đây để quyết định dứt khoát mức khuyến nghị cho **Tạp chí Q1** (và ánh xạ sang **Hội nghị AI**):

| Khuyến nghị (Journal) | Ánh xạ Hội nghị | Điểm Overall | Số lượng & Bản chất lỗi | Khả năng khắc phục trong 1 vòng sửa (Rebuttal Feasibility) |
|---|---|---|---|---|
| **Accept (Chấp nhận đăng ngay)** | Strong Accept / Accept | **8–10** | `0 Major Comments`, chỉ tối đa vài lỗi chính tả rất nhỏ không cần thẩm định lại. | Sẵn sàng xuất bản nguyên trạng (camera-ready). |
| **Minor Revision (Sửa nhỏ / Minor Review)** | Accept / Weak Accept | **7–8** | **`0 Major Comments`** (hoặc tối đa 1 câu hỏi làm rõ nhẹ không cần chạy lại mô hình chính); chủ yếu gồm các `Minor Comments` về diễn đạt, bổ sung chú giải hình/bảng, làm rõ một vài siêu tham số, thêm trích dẫn liên quan hoặc tiết chế nhẹ câu chữ ở Conclusion. | **Rất cao** (1–2 tuần): Không cần thiết kế lại mô hình, không cần huấn luyện lại quy mô lớn; ban biên tập có thể kiểm tra nhanh mà không nhất thiết gửi phản biện lại toàn bộ. |
| **Major Revision (Sửa lớn / Major Review)** | Borderline / Weak Reject | **4–6** | Có **$\ge 1$ Major Comments** quan trọng (thiếu ablation tách biến, thiếu đối chứng SOTA, sai sót số học trong bảng, mâu thuẫn công thức–sơ đồ, thiếu kiểm định thống kê $p$-value, thiếu xác nhận không gian vật lý của thước đo, thiếu đo FLOPs/độ trễ), **NHƯNG** tiền đề bài toán có ý nghĩa và lõi phương pháp vẫn có giá trị nếu được kiểm chứng lại đúng quy chuẩn. | **Khả thi trong 1 vòng sửa lớn** (1–3 tháng): Tác giả có thể chạy bổ sung thực nghiệm, tính lại bảng số liệu/thống kê, sửa công thức/hình vẽ và nộp lại để **phản biện vòng 2 thẩm định kỹ**. |
| **Reject (Từ chối)** | Reject / Strong Reject | **1–3** | Tồn tại **lỗi chí tử không thể vá trong 1 vòng sửa**: (a) rò rỉ dữ liệu nghiêm trọng làm toàn bộ kết quả vô giá trị và không có dữ liệu sạch thay thế; (b) đóng góp hoàn toàn không có tính mới (ghép nối tầm thường không mang lại cải thiện nào khi kiểm soát biến); (c) giả định cốt lõi sai hoàn toàn về mặt toán học/lâm sàng; hoặc (d) bài báo quá sơ sài, thiếu nhiều phần thí nghiệm cơ bản đòi hỏi phải nghiên cứu lại gần như từ đầu. | **Không khả thi trong 1 vòng Revision**: Cần thiết kế lại nghiên cứu căn bản và nộp như một bản thảo mới hoàn toàn. |

---

## 5. Phân loại 3 Trạng thái cho Cột 3 (Phần A)

| Mã (`data-verdict`) | Nhãn hiển thị | Điều kiện áp dụng |
|---|---|---|
| `answered` | **Đã trả lời trong paper** | Bài báo đã có dữ kiện/công thức/bảng số liệu giải đáp (chỉ rõ vị trí mục/bảng/hình). |
| `insufficient` | **Chưa đủ: Tác giả cần bổ sung/sửa trong bài** | Lỗ hổng thực sự trong bài báo hiện tại cần xử lý ở vòng Revision/Rebuttal. |
| `extension` | **Lỗ hổng mở rộng: Hướng nghiên cứu mới** | Vấn đề vượt ngoài phạm vi sửa bài hiện tại, thích hợp phát triển thành đề tài/bài báo kế tiếp. |

Mỗi thẻ Cột 3 luôn gồm đúng 3 tiểu mục: *(1) Đánh giá dựa trên paper hiện tại*, *(2) Việc bài báo cần làm để giải quyết*, *(3) Hướng mở rộng nghiên cứu mới (nếu có)*.
