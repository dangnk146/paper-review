# Quy trình Kiểm chứng Pháp y, Chống Ảo giác & Kiểm soát Thiên lệch Phản biện

Tài liệu này kết hợp cơ chế `Finding Contract` và `audit-skeptic` (`llm-peer-review`), tầng xác minh `\boxed_verification` (`Researcher`), danh mục ngụy biện thống kê (`archora-skills`) và **khung kiểm soát 5 thiên lệch nhận thức + đánh giá khả năng khắc phục (`AgentReview`, EMNLP 2024 Oral)**.

---

## 1. Kiểm soát 5 Thiên lệch Phản biện (từ `AgentReview`)

Nghiên cứu thực nghiệm của `AgentReview` trên hơn 53.800 tài liệu phản biện ICLR chỉ ra **37,1% biến thiên quyết định nhận/loại bài báo bắt nguồn từ thiên lệch của phản biện viên**. Để giữ tính khách quan tuyệt đối, áp dụng 5 quy tắc sau:

1. **Chống Thiên lệch Uy tín (`Authority Bias & Halo Effect`)**:
   - Đánh giá hoàn toàn mù theo bằng chứng trong văn bản, không để tên tác giả, danh tiếng viện nghiên cứu hay bố cục LaTeX/hình vẽ đẹp mắt làm giảm độ khắt khe.
2. **Chống Thiên lệch Neo ấn tượng đầu (`Anchoring Bias`)**:
   - Không kết luận `Reject` chỉ vì ấn tượng ban đầu kém ở Abstract hoặc không kết luận `Accept` chỉ vì Abstract viết mượt. Luôn kiểm tra khả năng sửa chữa thực tế của từng lỗi trước khi chốt khuyến nghị.
3. **Chống Hiệu ứng Bầy đàn & Lời phê tiêu cực cực đoan (`Groupthink & Malicious Bias`)**:
   - Áp dụng hình mẫu phản biện viên **Am hiểu sâu + Có trách nhiệm + Xây dựng nhưng Nghiêm khắc (`Knowledgeable + Responsible + Benign-but-Critical`)**: mọi lời phê đều phải đi kèm hướng chỉnh sửa khả thi thay vì chỉ trích suông.
4. **Chống Phản biện hời hợt (`Altruism Fatigue / Lazy Reviewer Prevention`)**:
   - Không viết nhận xét chung chung một câu. Mọi **Major Comment** bắt buộc cung cấp **$\ge 2$ bằng chứng hoặc luận cứ kỹ thuật cụ thể** (trích dẫn câu gốc, số liệu bảng, phép tính lại hoặc đối chiếu hình vẽ).
5. **Chống Lạm phát điểm (`Anti-Score-Inflation`)**:
   - Tuân thủ nghiêm thang điểm đã hiệu chỉnh ở `references/dl-audit-rubric.md`: không chấm $\ge 7/10$ nếu vẫn còn bất kỳ lỗi Major nào chưa được chứng minh hoặc sửa chữa.

---

## 2. Hợp đồng Bằng chứng cho Mỗi Phát hiện (Finding Contract)

Mỗi phát hiện (`P0-1..4` ở Phần 0 và `Q1..Qn` ở Phần A/B) phải thỏa mãn 4 điều kiện:
1. **Chứng cứ nguyên văn (Verbatim Quote Receipt)**: Trích đúng chuỗi nguyên văn trong bài báo để gắn `<mark>` kèm địa chỉ (`Section`, `Page`, `Eq.`, `Table`, `Fig.`, `Ref`). Không có vị trí bằng chứng cụ thể thì không đưa vào báo cáo.
2. **Tác động kỹ thuật rõ ràng & Quy tắc loại trừ ngược (`Inverted Skip Rule`)**: Một phát hiện chỉ được giữ lại khi có thể nêu gọn hậu quả thực tế trong một câu sắc nét; nếu phải kéo dài mới nghe có vẻ quan trọng thì loại bỏ (`SKIP`).
3. **Cấm từ ngữ rào đón mơ hồ (Banned Vague Hedges)**:
   - *Tiếng Việt*: `có vẻ như`, `có thể sẽ`, `đáng để cân nhắc`, `theo một nghĩa nào đó`, `phần nào đó`, `trong một số kịch bản nhất định`, `cần lưu ý rằng`, `có khả năng là`.
   - *Tiếng Anh*: `it appears`, `it is possible that`, `could potentially`, `consider whether`, `it may be worth`, `you might want to`, `arguably`, `in a sense`, `it is worth noting`, `somewhat`, `in certain scenarios`.
4. **Quy tắc chống bịa lỗi (`Anti-Phantom Rule`)**: Nếu một phần của bài báo chặt chẽ và không có lỗi, ghi nhận đạt yêu cầu thay vì cố tạo lỗi giả.

---

## 3. Đường biên Phân loại Mức độ (Severity Anchors)

| Mức độ | Màu highlight | Ngưỡng sàn bắt buộc (Không hạ cấp) |
|---|---|---|
| **Major (`major`)** | Đỏ nhạt / viền đỏ (`hl-major`) | (1) Rò rỉ dữ liệu hoặc ngụy lặp thống kê; (2) Sai số học làm sai lệch tuyên bố/bảng chính; (3) Mâu thuẫn trực tiếp giữa công thức, sơ đồ và lời văn hoặc lỗi toán học cốt lõi; (4) Thiếu Ablation Study / nhiễu biến hàm suy hao / baselines không công bằng; (5) Tuyên bố ở Abstract/Conclusion mâu thuẫn với số liệu bảng; (6) Thiếu kiểm định thống kê hoặc thiếu bằng chứng FLOPs/độ trễ cho tuyên bố lightweight; (7) Kế thừa kiến trúc lớn không trích dẫn hoặc bỏ sót tiêu chuẩn chuyên ngành bắt buộc. |
| **Minor (`minor`)** | Vàng hổ phách (`hl-minor`) | Nhầm số thứ tự hình/bảng, thiếu chú giải màu/nhãn trục, hình 2D minh họa mạng 3D, lặp hàng siêu tham số, thiếu trích dẫn gốc hoặc lệch năm/số liệu bảng tham khảo nhưng không làm đảo ngược kết luận chính. |
| **Question (`question`)** | Xanh lam (`hl-question`) | Câu hỏi đào sâu lý do thiết kế ("Tại sao chọn X thay vì Y?") hoặc gợi mở hướng nghiên cứu kế tiếp (ghép trạng thái `answered` hoặc `extension` ở Cột 3). |
| **Skip** | *(Bỏ qua)* | Sở thích văn phong cá nhân, lỗi dấu câu nhỏ không gây hiểu nhầm, suy đoán thiếu bằng chứng. |

---

## 4. Danh mục 14 Mã Lỗi Pháp y Deep Learning

| Mã lỗi | Tên gọi | Dấu hiệu nhận diện trên bản thảo (Không cần chạy code) |
|---|---|---|
| `DATA_LEAKAGE` | Rò rỉ dữ liệu | Chia tập theo slice/patch thay vì bệnh nhân; chuẩn hóa trên toàn dataset trước khi tách tập test; chọn epoch trên tập test. |
| `PSEUDOREPLICATION` | Ngụy lặp thống kê | Coi hàng trăm patch từ ít bệnh nhân là mẫu độc lập trong t-test/Wilcoxon làm thổi phồng t-score và giảm giả tạo p-value. |
| `ARITHMETIC_MISMATCH` | Sai lệch số học | Trung bình các fold/lớp sai phép cộng chia; thiếu một fold trong hàng Mean; sai số tham số chênh lệch; nhân thiếu hệ số thời gian suy luận. |
| `TRANSPOSED_NORM` | Sai chiều chuẩn hóa | Ma trận nhầm lẫn chuẩn hóa theo cột dự đoán thay vì hàng nhãn chuẩn (ground truth). |
| `EQ_FIG_CONFLICT` | Mâu thuẫn Công thức–Sơ đồ–Chữ | Phương trình có nhánh/tham số nhưng sơ đồ vẽ thiếu hoặc ngược thứ tự; phép cộng dư sau Softmax; tên lớp khác kích thước nhân trên hình. |
| `MATH_DEFECT` | Lỗi công thức toán học | Trọng số không chuẩn hóa ngoài phân số làm triệt tiêu hàm loss; thiếu $\epsilon$ gây chia cho 0 khi vắng lớp hiếm; thiếu ánh xạ giữa đầu ra Softmax và loss nhị phân. |
| `METRIC_SPACE_ERROR` | Sai không gian đo thước đo | Thu nhỏ ảnh bất đẳng hướng nhưng tính khoảng cách biên (`HD95 mm`) trên lưới voxel mà không quy đổi khoảng cách vật lý. |
| `MISSING_ABLATION` | Thiếu Ablation / Nhiễu biến | Đổi đồng thời kiến trúc và hàm suy hao/lịch trình huấn luyện; không cắt bỏ từng mô-đun con. |
| `UNFAIR_BASELINE` | Đối chứng không công bằng | Baselines tái cài đặt thấp bất thường không giải thích cấu hình; chép số từ bài khác có phép chia/độ phân giải khác nhau; thiếu SOTA cùng miền. |
| `WRONG_METRIC` | Thước đo không phù hợp | Dùng Accuracy cho dữ liệu mất cân bằng; thiếu kiểm định thống kê p-value hoặc độ lệch chuẩn; tuyên bố lightweight chỉ dựa vào số tham số mà thiếu FLOPs/latency. |
| `OVERCLAIMING` | Tuyên bố quá mức | Abstract/Conclusion khẳng định vượt trội mọi vùng/mọi thước đo nhưng bảng kết quả có vùng giảm hoặc tăng sai số. |
| `CHERRY_PICKING` | Minh họa thiên lệch | Chỉ trình bày vài ca dự đoán đẹp, thiếu chú giải, thiếu chỉ số từng ca và không có phân tích ca thất bại (failure cases). |
| `REPRO_GAP` | Thiếu chi tiết tái tạo | Thiếu số lượng bệnh nhân từng tập, thiếu siêu tham số (Dropout, GN groups, tỷ số attention, LR schedule, seed), thiếu công bố mã nguồn. |
| `CITATION_ANOMALY` | Bất thường trích dẫn | Thiếu trích dẫn công trình gốc (U-Net, ECA-Net...); trích dẫn sai chuyên ngành; lặp tài liệu tham khảo; lệch năm hoặc số liệu SOTA trong bảng tổng hợp. |

---

## 5. Quy trình Tự kiểm chứng 4 Bước (`Skeptic Pass`) & Kiểm thử Khả năng Khắc phục

### Bước 1 — Đối chiếu chứng cứ 4 chiều (`\boxed_verification`)
1. Phát biểu lỗi gọn trong 1 câu.
2. Trích đúng câu/phương trình/số bảng nguyên văn.
3. Viết rõ phép tính số học trung gian và kiểm tra lại ít nhất 2 lần.
4. Đọc chéo toàn bài (Implementation Details, Discussion, Appendix, chú thích hình/bảng) để chắc chắn tác giả chưa giải thích ở nơi khác.

### Bước 2 — Phản biện hoài nghi (`Skeptic Verdict` — Mặc định bác bỏ)
- `STANDS`: Chứng cứ nguyên văn rõ ràng, đã kiểm tra chéo, có $\ge 2$ luận cứ cụ thể (với Major) → **Giữ nguyên**.
- `DOWNGRADE`: Có thật nhưng không ảnh hưởng kết luận cốt lõi → **Hạ xuống Minor hoặc Question**.
- `SPLIT`: Một ý đúng và một ý suy diễn → **Chỉ giữ phần có chứng cứ**.
- `REFUTED`: Tác giả đã giải thích ở mục khác hoặc tính nhầm → **Loại bỏ**.

### Bước 3 — Kiểm chứng Trích dẫn & SOTA qua Web (`search_web`)
Kiểm tra các bài báo nền tảng bị bỏ sót, các con số SOTA bất thường trong bảng tổng hợp, hoặc trích dẫn nghi sai lĩnh vực/trùng lặp.

### Bước 4 — Kiểm thử Khả năng Khắc phục (`Rebuttal Feasibility` — Tổng hợp Area Chair)
Đặt câu hỏi chốt để phân định **Minor Revision vs Major Revision vs Reject**:
1. Có lỗi Major nào không? Nếu **không** → `Minor Revision` (hoặc `Accept` nếu gần như không còn lỗi).
2. Nếu có lỗi Major: Các lỗi này có thể xử lý trọn vẹn trong 1 vòng chỉnh sửa (tính lại bảng, sửa công thức/sơ đồ, chạy bổ sung ablation/baselines/thống kê) mà **không làm sụp đổ tiền đề cốt lõi** của bài báo không?
   - **Có thể xử lý trong 1 vòng sửa** → `Major Revision`.
   - **Phá hỏng tiền đề cốt lõi hoặc phải nghiên cứu lại từ đầu** → `Reject`.

---

## 6. Mục Bắt buộc: `Giới hạn kiểm tra (What I could not check)`
Luôn công khai trong Mục 7 của Phần B: (1) không thực thi mã nguồn bài báo; (2) siêu tham số, danh sách mã bệnh nhân hoặc phụ lục không công bố trong bản thảo; (3) giới hạn trực quan từ hình vẽ độ phân giải thấp hoặc số ca minh họa hạn chế.
