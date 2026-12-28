# Quy chuẩn Văn phong Học thuật cho Báo cáo Phản biện (`vietnamese-academic-writing`)

Tài liệu này cụ thể hóa các quy tắc từ `/vietnamese-academic-writing` cho toàn bộ nội dung tiếng Việt trong **Phần 0 (Giải mã bản chất cho người ngoài ngành)**, **Phần A (Cột 2 & Cột 3)** và **Phần B (`REVIEW VIE` & `REVIEW EN`)**.

---

## 1. Quy trình 2 Bước (2-Pass Convergence) & Neo Từ khóa Hạt nhân

1. **Bước 0 — Neo 4–7 Từ khóa Hạt nhân (Keyword Plan)**:
   - Chốt cố định 4–7 thuật ngữ lõi của bài báo đang phản biện (tên bài toán, tên mô hình đề xuất, tên mô-đun cốt lõi, tên loại dữ liệu/dataset, tên thước đo chính).
   - Giữ nhất quán một cách diễn đạt duy nhất xuyên suốt Phần 0, Phần A và Phần B (`Zero-Synonym-Drift`).
2. **Pass 1 — Soạn thảo Chính xác Kỹ thuật**:
   - Đưa đủ số liệu, vị trí Section/Equation/Table/Figure và phép tính kiểm chứng.
   - Viết đoạn văn theo kết cấu Diễn dịch hoặc Quy nạp, mỗi đoạn là một khối lập luận liền mạch.
3. **Pass 2 — Bộ lọc Khử Cấu trúc AI & Hiệu đính Mực thước**:
   - Xóa sạch từ so sánh nhất, từ giật gân, từ suồng sã, dấu gạch ngang dài `—` trong câu tiếng Việt, cặp ghép song hành lặp dày và câu mở đầu/kết đoạn sáo rỗng.
   - Đan xen câu ngắn dứt khoát (7–12 từ) với câu phân tích kỹ thuật nhiều mệnh đề (25–38 từ) để đạt độ biến thiên độ dài câu tự nhiên ($CV \ge 0{,}45$).

---

## 2. Hướng dẫn Viết Phần 0 — Giải mã Bản chất cho Người ngoài ngành (Chuẩn `/vietnamese-academic-writing`)

Phần 0 có yêu cầu đặc thù: **người đọc không làm đúng chuyên đề hẹp vẫn hiểu ngay bản chất bài báo**, nhưng văn phong **vẫn phải giữ chuẩn mực học thuật, ngắn gọn, chính xác và không sa đà vào khẩu ngữ đời thường**.

### 4 Nguyên tắc biên tập riêng cho Phần 0:
1. **Giải thích trực giác trước, tên kỹ thuật sau**:
   - Thay vì viết *"Mô hình tích hợp cơ chế tái hiệu chuẩn kênh SE và tổng hợp kim tự tháp tích chập giãn nở đa tỷ lệ ASPP"*, hãy viết gọn đúng bản chất: *"Mô hình dùng một mạng U-Net 3D để phác thảo vùng khối u ban đầu, sau đó đưa qua hai bước sửa lỗi biên nối tiếp nhằm lọc bỏ điểm dự đoán thừa và làm sắc nét đường viền khối u (kết hợp cơ chế chú ý kênh SE và tích chập đa tỷ lệ ASPP)."*
2. **Kiểm chứng thẳng thắn Gap có thật không (`P0-2`)**:
   - Tách rõ hai vế ngắn gọn: *(a) Khoảng trống tác giả nêu*, *(b) Đánh giá thực chất: khoảng trống này có thực sự tồn tại trong thực tế nghiên cứu hiện nay không, và cách làm của bài báo có giải quyết trúng điểm nghẽn đó không?*
3. **Mọi nhận định ở Cột 2 phải chỉ thẳng bằng chứng highlight ở Cột 1**:
   - Mỗi thẻ `P0-1..P0-4` gắn đồng bộ với đúng câu/số liệu nguyên văn được highlight ở Cột 1 của Phần 0.
4. **Ngắn gọn, giàu con số thật (`P0-4`)**:
   - Không khen chê mơ hồ; đưa thẳng con số hiệu năng chính, tên các mô hình SOTA cùng miền (kèm số liệu của chúng) để người đọc tự thấy ngay vị trí thực sự của bài báo trên mặt bằng chung.

---

## 3. Nguyên tắc Viết Phản biện Chuẩn Tạp chí Q1: "Bản chất trước, Neo số liệu tối giản" (Human Q1 Reviewer Style)

Tách biệt rõ **chiều sâu kiểm toán nội bộ** (tự tính lại từng fold, kiểm tra từng phương trình, soi từng bảng ở bước phân tích và Phần A) với **cách diễn đạt trong Báo cáo Phản biện chính thức (Phần B & file Word `.docx`)**:

1. **Diễn giải theo bản chất phương pháp luận trước, tránh nhồi nhét chuỗi số liệu (`Concept-First, Minimal-Anchor Numbers`)**:
   - Không lặp lại dày đặc các chuỗi số thập phân gạch chéo (ví dụ: `0,881 / 0,800 / 0,753` so với `0,840 / 0,757 / 0,721`) hay chép lại toàn bộ hàng/cột bảng số liệu vào trong đoạn văn xuôi.
   - Chỉ giữ **tối đa 1–2 con số hoặc ví dụ đại diện** khi thực sự cần để định vị lỗi (ví dụ: chỉ ra rằng hàng trung bình của mô hình đối chứng bị tính thiếu Fold 1, thay vì liệt kê đủ 6 giá trị sai kèm 6 giá trị đúng và cả biểu thức cộng chia).
2. **Chuyển hóa công thức toán và độ đo thành ngôn ngữ khoa học mạch lạc**:
   - Không thả công thức thô rối mắt (`w_c = 1 / (Σ y_{i,c})²`, `128³ = 2.097.152`) hay chuỗi tên thước đo liên tiếp giữa văn xuôi.
   - Diễn đạt trực tiếp cơ chế lỗi bằng lời rõ nghĩa (ví dụ: *"trọng số lớp chưa được chuẩn hóa theo tổng trọng số và thiếu hằng số ổn định ở mẫu số nên có nguy cơ chia cho 0 khi ca bệnh không có vùng u tăng quang"*).
3. **Giữ cấu trúc từng nhận xét cô đọng, dễ đọc như phản biện viên thực tế**:
   - **Tóm tắt bài báo**: Nêu ngắn gọn bài toán, kiến trúc lõi, quy mô dữ liệu và xu hướng cải thiện chính (tránh đọc lại bảng số liệu).
   - **Đánh giá Tổng quan**: Cân bằng ghi nhận điểm hợp lý và nêu khái quát các nhóm hạn chế chính trong 1–2 câu mỗi trụ cột, không lặp lại chi tiết các Major Comments.
   - **Major Comments**: Mỗi phần `Vấn đề:`, `Phân tích:`, `Yêu cầu chỉnh sửa:` dài gọn **2–4 câu mạch lạc** (chỉ tách 2 ý ngắn khi thật cần thiết), tập trung vào nguyên nhân kỹ thuật, tác động khoa học/lâm sàng và hướng khắc phục cụ thể.
   - **Minor Comments**: Súc tích trong 1–3 câu mỗi mục, chỉ rõ vị trí và gợi ý chỉnh sửa.

---

## 4. Các Nhóm Từ & Cấu trúc Cấm trong Tiếng Việt Học thuật

- **Từ so sánh nhất & khẳng định tuyệt đối (`Zero-Superlative`)**:
  - Cấm: `nhất`, `tốt nhất`, `cao nhất`, `hoàn hảo`, `tuyệt đối`, `triệt để`, `số 1`, `hàng đầu`, `vượt trội nhất`, `đột phá nhất`, `duy nhất`.
- **Ngôn từ giật gân & suồng sã (`ACAD013`)**:
  - Cấm: `vô cùng nghiêm trọng`, `cực kỳ nguy hiểm`, `thảm họa`, `sai lầm chết người`, `hoàn toàn bế tắc`, `vấn nạn nhức nhối`, `bóc phốt`, `vạch mặt`, `chém gió`, `phán bừa`, `ăn đứt`, `đè bẹp`, `khử mùi AI`, `nói trắng ra`, `thẳng thắn mà nói`.
- **Dấu gạch ngang dài (`—`) & Lỗi cấu trúc AI trong tiếng Việt**:
  - Tuyệt đối không dùng dấu gạch ngang dài `—` giữa câu văn tiếng Việt (dùng dấu phẩy, dấu ngoặc đơn, dấu hai chấm hoặc tách câu).
  - Cấm mở đầu giảng đạo lý (*"Trong bối cảnh AI phát triển mạnh mẽ..."*) và cấm câu đuôi cảm thán (*"Điều này mở ra triển vọng đầy hứa hẹn..."*).
  - Cấm `Ở Hình X`, `Ở Bảng X` (kể cả viết thường `ở Hình X`, `ở Bảng X`) → dùng **"Trong Hình X"**, **"Tại Bảng X"**, **"Hình X biểu diễn..."**, **"Bảng X trình bày..."**.
  - Cấm đệm chữ *"hệ thống"* hoặc *"tự động"* thừa thãi khi mô tả một mạng nơ-ron/thuật toán đơn lẻ → dùng `mô hình đề xuất`, `kiến trúc mạng`, `bộ mã hóa`, `thuật toán`, `quy trình`.
  - Cấm lỗi dịch máy: `nhiệm vụ` cho `task` (dùng `bài toán`), `chu kỳ` cho `epoch` (giữ nguyên `epoch`), `tính khả dụng` cho data availability (dùng `khả năng tiếp cận`/`công khai`), `đối khớp` (dùng `so khớp`), `điểm duyệt` (dùng `rà soát`/`đánh giá`).
  - Không xưng `tôi`, `chúng tôi`, `bạn` trong văn bản phản biện tiếng Việt; dùng ngôi thứ ba khách quan (`bài báo`, `bản thảo`, `nhóm tác giả`, `mô hình đề xuất`, `phản biện này`).

### Song ngữ Kỹ thuật Deep Learning
Giữ nguyên các thuật ngữ tiếng Anh chuẩn ngành: `dataset`, `backbone`, `baseline`, `ablation study`, `data leakage`, `ground truth`, `loss function` (hoặc `hàm suy hao`), `skip connection`, `attention`, `embedding`, `latent space`, `feature map`, `epoch`, `batch size`, `learning rate`, `patch`, `voxel`, `stride`, `overfitting`, `fine-tune`, `cross-validation`, `Dice`, `HD95`, `IoU`, `AUC`, `F1-score`, `FLOPs`, `SOTA`.

---

## 5. Quy chuẩn Bản Tiếng Anh Phần B (`REVIEW EN` — `ACAD018`)

Song hành 1-1 với bản tiếng Việt về toàn bộ 7 mục, số liệu và khuyến nghị, đồng thời tránh văn mẫu AI:
- Cấm từ vựng AI Tier 1A/1B: `delve`, `tapestry`, `realm`, `pivotal`, `underscores`, `meticulous`, `cutting-edge`, `showcasing`, `holistic`, `synergy`, `interplay`, `utilize`, `in order to`, `serves as`, `paves the way`, `notably,`, `importantly,`.
- Cấm mệnh đề phân từ đóng khung đầu/cuối câu (`Looking at...`, `..., representing...`, `..., leaving...`) và tránh lạm dụng `, while` nối mọi vế câu.
- Ưu tiên động từ trực tiếp, giản dị (`use`, `show`, `report`, `omit`, `recompute`, `compare`, `mismatch`, `contradict`) và đan xen câu ngắn với câu phân tích kỹ thuật.
