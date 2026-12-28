---
name: dl-paper-review
description: >-
  Phân tích và phản biện chuyên sâu bài báo học sâu (Deep Learning: CV, Y sinh/Tín hiệu y tế, NLP, Chuỗi thời gian)
  theo quy trình pháp y 3 tầng không cần chạy mã nguồn của bài báo, tích hợp cơ chế chống thiên lệch và tổng hợp Area Chair
  từ AgentReview, AI-Scientist, Researcher, llm-peer-review và archora-skills. Xuất ra file index.html độc lập gồm 3 phần:
  Phần 0 (Chuẩn bị 2 cột đồng bộ highlight: Nguyên văn paper | Giải mã bản chất, kiểm chứng Gap và đối chiếu SOTA cho người ngoài ngành),
  Phần A (Ma trận soi chiếu 3 cột đồng bộ: Nguyên văn paper có highlight | Câu hỏi "Tại sao?" | Đánh giá khả năng trả lời,
  yêu cầu chỉnh sửa và hướng mở rộng), và Phần B (Báo cáo phản biện học thuật song ngữ Việt-Anh theo chuẩn /vietnamese-academic-writing
  kèm bảng điểm định lượng, phân định rõ Major/Minor Revision và đánh giá khả năng khắc phục). Sau khi hoàn tất index.html,
  skill chủ động hỏi người dùng có xuất thêm báo cáo phản biện song ngữ (REVIEW VIE + REVIEW EN) ra file Word
  <PAPER_ID>_reviewer.docx theo mẫu templates/review-template.docx hay không.
  Kích hoạt khi người dùng yêu cầu phân tích paper, review paper Deep Learning, phản biện bài báo AI/Y sinh,
  tạo file index.html soi chiếu bài báo, xuất file Word phản biện hoặc đánh giá bản thảo trước khi nộp tạp chí Q1 / hội nghị AI.
license: MIT
metadata:
  version: "2.0.0"
  domain: "Deep Learning Academic Peer Review"
---

# Deep Learning Forensic Paper Review (`dl-paper-review` v2.0)

Bộ kỹ năng chuyên biệt để **giải mã, kiểm toán học thuật và phản biện các bài báo Deep Learning** (Thị giác máy tính, Ảnh & Tín hiệu Y sinh, Xử lý ngôn ngữ tự nhiên, Chuỗi thời gian) theo chuẩn tạp chí Q1 quốc tế (Elsevier, IEEE Transactions, Springer) và hội nghị AI hàng đầu (NeurIPS, ICLR, CVPR, MICCAI).

Mọi phân tích đánh giá **đúng bản chất toán học, phương pháp luận, dữ liệu và thực nghiệm trực tiếp trên bản thảo mà không chạy mã nguồn**, kết xuất thành một file `index.html` duy nhất gồm **3 phần liên kết đồng bộ** với hệ thống màu sắc thái rõ ràng theo mức độ quan trọng và bố cục thả dài tự nhiên (không khóa `100vh`, không thanh cuộn lồng nhau, có đường nối SVG + Spotlight đồng bộ giữa các cột):
- **Phần 0 — Chuẩn bị & Giải mã Bản chất Paper (2 cột đồng bộ highlight)**:
  - *Cột 1*: Các đoạn nguyên văn then chốt của bài báo có gắn `<mark>` định vị chính xác bằng chứng.
  - *Cột 2*: Giải thích ngắn gọn, đúng bản chất cho **người không làm cùng chuyên đề cũng hiểu được** (viết theo `/vietnamese-academic-writing`), trả lời 4 câu hỏi cốt lõi: (1) Bản chất bài toán là gì? (2) Research Gap bài báo đặt ra là gì và Gap đó có thực sự tồn tại/thuyết phục không? (3) Cơ chế giải quyết cốt lõi là gì? (4) Các con số, mô hình SOTA và mức cải thiện thực chất ra sao?
- **Phần A — Ma trận Soi chiếu 3 cột đồng bộ**:
  - *Cột 1*: Toàn văn nguyên bản tiếng Anh bài báo theo từng mục, công thức KaTeX, bảng biểu, khung mô tả hình sau soi trực quan, có highlight `<mark>` theo mức độ.
  - *Cột 2*: Câu hỏi "Tại sao?" và phản biện chuyên sâu bằng tiếng Việt học thuật.
  - *Cột 3*: Phân loại 3 trạng thái (`Đã trả lời trong paper` | `Chưa đủ: Tác giả cần bổ sung/sửa` | `Lỗ hổng mở rộng: Hướng nghiên cứu mới`) với 3 tiểu mục tách bạch.
- **Phần B — Báo cáo Phản biện Học thuật (Chuẩn mẫu Word nộp tạp chí, Song ngữ VI / EN)**:
  - **Trang Review chuẩn Word (`.word-page`)**: Trình bày bám sát bố cục file Word phản biện tạp chí (header tên tạp chí + ngày, tiêu đề đỏ **`REVIEW VIE`** / **`REVIEW`**, tên bài báo căn giữa, các mục tiêu đề màu xanh dương đậm **`Tóm tắt bài báo`** [gồm tóm tắt nghiên cứu, `Tập dữ liệu thực nghiệm:`, **`Kết quả`**], **`Đánh giá Tổng quan`** [4 gạch đầu dòng: `Tính mới & đóng góp`, `Phương pháp luận`, `Tính Minh bạch & Tái tạo`, `Chất lượng Trình bày`], **`Major Comments`** [mỗi `Comment X - Tiêu đề` màu đỏ đậm kèm 3 dòng **`Vấn đề:`**, **`Phân tích:`**, **`Yêu cầu chỉnh sửa:`** và nút nhảy về Phần A], **`Minor Comments`** [`#1`, `#2` chỉ rõ vị trí và chú thích], và chân trang `Xin cảm ơn! / ------------------- Hết -------------------`).
  - **Khung Thẩm định Nội bộ & Area Chair (`.dashboard-card`)**: Đặt gọn phía trên/dưới trang Word (tự động ẩn khi In/Copy nộp tạp chí), gồm bảng điểm đèn giao thông (`1–4`, `Overall 1–10`, `Confidence 1–5`), tổng hợp Area Chair & Khả năng khắc phục (`Rebuttal Feasibility`), Checklist từng mục và `Giới hạn kiểm tra`.

---

## Nguyên tắc Bắt buộc (Hard Guardrails)

1. **TUYỆT ĐỐI KHÔNG CHẠY MÃ NGUỒN CỦA BÀI BÁO (`No-Code-Execution Policy`)**:
   - Không clone, cài đặt, chạy thử, gỡ lỗi hay thực nghiệm lại mã nguồn do tác giả công bố.
   - Kiểm toán toàn diện trên bản thảo: phương trình toán học, chiều tensor, sơ đồ kiến trúc, thiết kế chia tập dữ liệu, kiểm toán số học thủ công từ bảng/hình, thống kê, tuyên bố và trích dẫn.
2. **KIỂM SOÁT 5 THIÊN LỆCH PHẢN BIỆN (từ `AgentReview` — EMNLP 2024 Oral)**:
   - *Chống Authority Bias / Halo Effect*: Đánh giá mù theo chứng cứ, không nương tay vì tên tác giả, trường đại học hay độ bóng bẩy của hình vẽ.
   - *Chống lạm phát điểm (Anti-Score-Inflation)*: Không chấm $\ge 7/10$ cho bản thảo trước vòng chỉnh sửa nếu thiếu tính mới rõ rệt hoặc còn bất kỳ lỗi cốt lõi (Major) nào chưa được chứng minh.
   - *Chống Anchoring Bias*: Đánh giá tách bạch giữa lỗi có thể khắc phục trong 1 vòng chỉnh sửa (`Major Revision`) với lỗi phá hỏng tiền đề cốt lõi (`Reject`).
   - *Chống Groupthink & Altruism Fatigue*: Giữ lập trường phản biện có trách nhiệm, am hiểu sâu và mang tính xây dựng (`Knowledgeable + Responsible + Benign-but-Critical`), không chê bai vô căn cứ nhưng không bỏ qua lỗi kỹ thuật.
3. **TUÂN THỦ NGHIÊM NGẶT `/vietnamese-academic-writing` & VĂN PHONG PHẢN BIỆN Q1 THỰC TẾ**:
   - Toàn bộ nội dung tiếng Việt (Phần 0 Cột 2, Phần A Cột 2–3, Phần B bản VI) phải qua quy trình 2-Pass: neo 4–7 từ khóa hạt nhân, cấm từ so sánh nhất (`nhất`, `tốt nhất`, `hoàn hảo`, `tuyệt đối`, `triệt để`, `hàng đầu`, `duy nhất`), cấm ngôn từ giật gân/suồng sã, cấm dấu gạch ngang dài `—` giữa câu tiếng Việt, cấm văn mẫu AI và từ khẩu ngữ (`Ở Hình`, `Ở Bảng`).
   - **Nguyên tắc "Bản chất trước, Neo số liệu tối giản" ở Phần B và file Word**: Kiểm toán số học/công thức kỹ ở hậu trường và Phần A, nhưng khi viết báo cáo Phần B phải diễn đạt theo logic phương pháp luận gọn gàng, dễ đọc như phản biện viên tạp chí Q1 thật; không nhồi chuỗi độ đo, ma trận, phép tính hay công thức thô dày đặc trong văn xuôi, chỉ giữ 1–2 ví dụ neo tiêu biểu khi cần định vị lỗi.
   - Bản tiếng Anh ở Phần B (`REVIEW EN`) tuân thủ quy tắc `ACAD018` (tự nhiên, động từ trực tiếp, không dùng từ AI Tier 1A/1B).
4. **CHỐNG ẢO GIÁC & HỢP ĐỒNG BẰNG CHỨNG (`Zero-Hallucination & Evidence Grounding`)**:
   - Mọi highlight ở Phần 0 và Phần A phải là **chuỗi nguyên văn chính xác** xuất hiện trong bài báo.
   - Mọi Major Comment bắt buộc có $\ge 2$ bằng chứng/luận cứ cụ thể và vượt qua tầng tự kiểm chứng hoài nghi (`Skeptic Pass`). Không bịa lỗi (`Anti-Phantom Rule`).

---

## Tài liệu Tham chiếu (Bắt buộc đọc trước khi thực hiện)

- [references/dl-audit-rubric.md](references/dl-audit-rubric.md): **Quy định cấu trúc từng phần của bản Review (Phần 0, A, B)**, khung 4 góc nhìn Deep Learning, **thang điểm chi tiết từng bậc (1–4, 1–10, 1–5)**, khung 5 lý do chấp nhận / 7 lý do từ chối (`AgentReview`), và **bảng tiêu chí phân định rõ `Accept` / `Minor Revision` / `Major Revision` / `Reject` và `Major Comment` vs `Minor Comment`**.
- [references/forensic-verification.md](references/forensic-verification.md): Hợp đồng bằng chứng, 5 nguyên tắc chống thiên lệch (`AgentReview`), danh mục 14 mã lỗi pháp y Deep Learning, quy trình tự kiểm chứng 4 bước (`Skeptic Pass`), kiểm thử khả năng khắc phục (`Rebuttal Feasibility`) và mục `Giới hạn kiểm tra`.
- [references/academic-review-style.md](references/academic-review-style.md): Quy chuẩn hành văn `/vietnamese-academic-writing`, hướng dẫn viết **Phần 0 dễ hiểu cho người ngoài ngành nhưng đúng bản chất khoa học**, song ngữ kỹ thuật DL và chuẩn tiếng Anh `ACAD018`.
- [templates/report-template.html](templates/report-template.html): Mẫu HTML/CSS/JS tĩnh 3 Tab (`Phần 0` | `Phần A` | `Phần B`), bố cục thả dài tự nhiên không thanh cuộn lồng nhau, đường nối SVG cong + Spotlight + thanh điều hướng nhanh giữa các cột, hệ thống màu sắc thái theo độ quan trọng, trang Review chuẩn mẫu Word, KaTeX, nhảy chéo Phần B → Phần A, In/Xuất PDF và Copy Review chuẩn Word (VI/EN).
- [templates/review-template.docx](templates/review-template.docx): Mẫu Word (`.docx`) song ngữ chuẩn nộp tạp chí gồm Phần 1 (`REVIEW VIE`) và Phần 2 (`REVIEW` tiếng Anh) tách trang, giữ nguyên header tên tạp chí + ngày (`{{JOURNAL_NAME}}`, `{{REVIEW_DATE}}`), số trang footer, tiêu đề đỏ (`Title`), mục xanh dương đậm (`Heading 2`), bullet chuẩn và tiêu đề Major Comment đỏ (`#EE0000`).

---

## Quy trình Thực thi 5 Giai đoạn (5-Stage Execution Workflow)

```mermaid
flowchart TD
    S0["Giai đoạn 0: Đọc toàn diện PDF/DOCX\n(page_text + page_image cho Hình/Bảng/Công thức)\n& Chốt 4-7 Từ khóa Hạt nhân"] --> S1["Giai đoạn 1: Xây dựng Phần 0 (Chuẩn bị)\nGiải mã bản chất bài toán, kiểm chứng Gap có thật không,\ncơ chế lõi & đối chiếu SOTA cho người ngoài ngành"]
    S1 --> S2["Giai đoạn 2: Soi chiếu pháp y 4 góc nhìn (Phần A)\n(Kiến trúc/Toán | Dữ liệu/Thống kê/Số học | Tính mới/Trích dẫn | Minh bạch/Trình bày)"]
    S2 --> S3["Giai đoạn 3: Cổng Kiểm chứng Hoài nghi (Skeptic Pass)\n+ Kiểm toán số học + Tra cứu web + Tổng hợp Area Chair\n(Chấm điểm 1-10 & phân định Accept/Minor/Major/Reject)"]
    S3 --> S4["Giai đoạn 4: Chuẩn hóa Văn phong 2-Pass\n(/vietnamese-academic-writing + ACAD018 EN)\n& Lắp ráp index.html theo khối + Xác thực chéo"]
    S4 --> S5["Giai đoạn 5 (Chủ động hỏi người dùng):\nXuất file Word song ngữ <PAPER_ID>_reviewer.docx\ntừ templates/review-template.docx"]
```

### Giai đoạn 0: Thu nhận toàn diện, Trích xuất Hình vẽ & Kiểm tra trực quan
1. Đọc toàn bộ bản thảo bằng `read_file` theo cửa sổ 6–10 trang (`page_text`) từ trang 1 đến hết tài liệu tham khảo.
2. **Bắt buộc trích xuất & soi trực quan TOÀN BỘ hình vẽ của bài báo (`Figure 1..N`)**:
   - Đọc trực quan (`page_image`) mọi trang chứa sơ đồ kiến trúc, biểu đồ kết quả, ma trận nhầm lẫn và ảnh minh họa định tính.
   - **Trích xuất ảnh thật từng hình từ PDF** vào thư mục `assets/figures/fig1.png` ... `figN.png` bằng `pymupdf` (`page.get_pixmap(clip=rect, dpi=180)` theo đúng vùng bao hình vẽ phía trên từng chú thích `Figure X:` để giữ nguyên cả hình vẽ vector, mũi tên và nhãn chữ; lưu ý đây là thao tác bóc tách tài liệu PDF, **không phải chạy mã nguồn của bài báo**).
   - Mở kiểm tra lại từng ảnh đã cắt bằng `read_file` để chắc chắn không bị cắt mất nhãn và rà soát đủ 5 tiêu chí kiểm toán trực quan (đối chiếu chữ–sơ đồ–công thức, 2D vs 3D, thứ tự chuẩn hóa xác suất, chú giải/nhãn trục, ca thất bại).
3. Xác định Venue mục tiêu (Tạp chí Q1 hay Hội nghị Top AI), miền DL và lập **Bảng 4–7 Từ khóa Hạt nhân**.

### Giai đoạn 1: Chuẩn bị & Giải mã Bản chất (Phần 0)
Dựa trên toàn bộ bản thảo đã đọc và tra cứu bối cảnh SOTA, soạn **Phần 0** theo bố cục **2 cột đồng bộ**:
- Chọn các đoạn trích nguyên văn tiêu biểu từ Abstract, Introduction, Methodology và Results/SOTA table đặt ở Cột 1 và gắn highlight `<mark data-p0id="P0-1">` ... `<mark data-p0id="P0-4">` vào đúng câu chữ làm căn cứ.
- Viết Cột 2 bằng tiếng Việt mạch lạc cho **người ngoài ngành cũng đọc hiểu bản chất** (không dùng câu sáo rỗng, không dịch máy):
  - `P0-1`: Bản chất bài toán và bối cảnh ứng dụng.
  - `P0-2`: Research Gap tác giả nêu ra + **Kiểm chứng thực chất: Gap có thật không và bài báo có đánh trúng Gap không?**
  - `P0-3`: Cơ chế giải quyết cốt lõi (kiến trúc/thuật toán làm gì trong thực tế).
  - `P0-4`: Các con số trọng tâm, đối chiếu thực tế với các mô hình SOTA cùng miền và điểm đáng chú ý/cần thận trọng.

### Giai đoạn 2: Soi chiếu Pháp y 4 Góc nhìn (Phần A)
Thực hiện kiểm toán qua 4 lăng kính trong [references/dl-audit-rubric.md](references/dl-audit-rubric.md):
1. *Kiến trúc, Toán học & Tính nhất quán Sơ đồ* (đối chiếu 3 chiều Chữ $\leftrightarrow$ Công thức $\leftrightarrow$ Hình vẽ, chiều tensor, kế thừa kiến trúc).
2. *Dữ liệu, Thống kê, Rò rỉ & Kiểm toán Số học* (phân chia cấp bệnh nhân, ngụy lặp, đơn vị vật lý của thước đo, tính tay lại mọi trung bình/tổng/tham số/tốc độ, ablation & baselines).
3. *Tính mới, Tuyên bố quá mức & Toàn vẹn Trích dẫn* (đối chiếu Abstract/Conclusion với bảng kết quả, tra cứu web xác minh SOTA và trích dẫn nghi ngờ).
4. *Tính minh bạch trên văn bản & Trình bày* (siêu tham số, hằng số, mã nguồn, lỗi hình/bảng/chú thích).

### Giai đoạn 3: Kiểm chứng Hoài nghi (`Skeptic Pass`) & Tổng hợp Area Chair
Áp dụng [references/forensic-verification.md](references/forensic-verification.md) và [references/dl-audit-rubric.md](references/dl-audit-rubric.md):
1. Thẩm định từng ứng viên phát hiện với giả định mặc định bác bỏ (`REFUTE`), đọc chéo toàn bài, tính lại số học 2 lần và giữ lại các phát hiện đạt chuẩn (`STANDS` / `DOWNGRADE` / `SPLIT`).
2. Phân loại mỗi `Q{n}` theo mức độ (`major`, `minor`, `question`) và trạng thái Cột 3 (`answered`, `insufficient`, `extension`).
3. Đóng vai **Inclusive Area Chair** (theo `AgentReview`): tổng hợp Lý do Chấp nhận (Strengths) đối trọng Lý do Từ chối/Sửa lớn (Weaknesses), đánh giá **Khả năng khắc phục trong vòng Revision (`Rebuttal Feasibility`)**, chấm điểm có kiểm soát lạm phát điểm và ra quyết định chuẩn xác (`Accept`, `Minor Revision`, `Major Revision`, hoặc `Reject`) theo bảng tiêu chí phân định.

### Giai đoạn 4: Chuẩn hóa Văn phong 2-Pass & Lắp ráp `index.html` Theo khối
1. Áp dụng bộ lọc 2-Pass của `/vietnamese-academic-writing` cho toàn bộ tiếng Việt (Phần 0, Phần A, Phần B VI) và `ACAD018` cho Phần B EN.
2. Khởi tạo `index.html` từ [templates/report-template.html](templates/report-template.html) với các điểm neo comment (`INSERT_P0_COL1`, `INSERT_P0_COL2`, `INSERT_COL1_SECTIONS`, `INSERT_COL2_CARDS`, `INSERT_COL3_CARDS`, `INSERT_PARTB_VI`, `INSERT_PARTB_EN`).
3. Điền từng khối độc lập bằng `edit_file` để tuyệt đối không bị cắt cụt nội dung. Trong Cột 1 Phần A, **nhúng trực tiếp toàn bộ ảnh đã trích xuất (`<img class="paper-fig-img" src="assets/figures/figX.png" ... />`) vào trong từng `.figure-box`** kèm chú thích gốc và hộp `Ghi chú soi trực quan` để người đọc bấm phóng to đối chiếu ngay với câu hỏi ở Cột 2.
4. Chạy kiểm định cuối cùng: 0 placeholder sót lại, khớp 1-1 mã `P0-*` (Phần 0) và `Q*` (Phần A & nhảy chéo Phần B), cú pháp JS hợp lệ và 0 lỗi từ cấm `/vietnamese-academic-writing`.

### Giai đoạn 5: Hỏi chủ động & Xuất file Word Song ngữ (`<PAPER_ID>_reviewer.docx`)
Ngay sau khi bàn giao `index.html` (trừ trường hợp người dùng đã yêu cầu xuất Word ngay từ đầu), **chủ động hỏi người dùng**:
> *"Bạn có muốn xuất thêm báo cáo phản biện song ngữ (REVIEW VIE + REVIEW EN) ra file Word `<PAPER_ID>_reviewer.docx` theo mẫu chuẩn tạp chí không?"*

Khi người dùng đồng ý (hoặc đã yêu cầu sẵn):
1. **Quy tắc đặt tên tệp theo ID bài báo (`<PAPER_ID>`)**:
   - Trích xuất chính xác `Manuscript Number` / `Paper ID` trên trang đầu bài báo (ví dụ: `BSPC-D-26-18712` $\rightarrow$ `BSPC-D-26-18712_reviewer.docx`, hoặc mã arXiv `2501.12345` $\rightarrow$ `2501.12345_reviewer.docx`).
   - Nếu bản thảo không có mã ID định danh, đặt theo tên file bài báo gốc đã chuẩn hóa (`<paper-filename>_reviewer.docx`).
   - **Kiểm tra an toàn ghi đè**: Nếu `<PAPER_ID>_reviewer.docx` đã tồn tại trong thư mục làm việc, phải hỏi xác nhận trước khi ghi đè hoặc đề xuất thêm hậu tố phân biệt (ví dụ `<PAPER_ID>_<model-name>_reviewer.docx`).
2. **Quy trình sinh `.docx` từ `templates/review-template.docx` (Không chạy code của bài báo)**:
   - Mở `templates/review-template.docx` bằng `python-docx` để kế thừa nguyên vẹn bộ style (`Title`, `Heading 2`, `List Paragraph`, `Normal`), lề trang, header (`{{JOURNAL_NAME}}`, `{{REVIEW_DATE}}`), footer đánh số trang và màu đỏ `#EE0000` cho tiêu đề `Comment X`.
   - Cập nhật `{{JOURNAL_NAME}}` (tên tạp chí/hội nghị) và `{{REVIEW_DATE}}` (`DD/MM/YYYY`) trong header.
   - Đổ nội dung **Phần 1 (`REVIEW VIE`)** đồng bộ với trang Word ở Phần B của `index.html`, chèn ngắt trang (`doc.add_page_break()`), sau đó đổ **Phần 2 (`REVIEW`)** bản tiếng Anh tương ứng.
   - Lưu thành `<PAPER_ID>_reviewer.docx` và đọc kiểm tra lại bằng `read_file` (`page_image`) để đảm bảo sạch định dạng và không còn chuỗi giữ chỗ `<<...>>` hoặc `{{...}}`.
