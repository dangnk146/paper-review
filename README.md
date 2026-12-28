# Deep Learning Forensic Paper Review (`dl-paper-review`)

Bộ kỹ năng (Antigravity Skill) chuyên sâu để phân tích, kiểm toán pháp y và phản biện các bài báo học sâu (**Deep Learning**: Thị giác máy tính, Ảnh & Tín hiệu Y sinh, NLP, Chuỗi thời gian) theo chuẩn tạp chí Q1 (Elsevier, IEEE Transactions, Springer) và hội nghị AI hàng đầu (NeurIPS, ICLR, CVPR, MICCAI) — **hoàn toàn không cần chạy mã nguồn của bài báo**.

## Điểm nổi bật

- **Không thực thi mã nguồn bài báo (`No-Code-Execution Policy`)**: Kiểm toán trực tiếp trên phương trình toán học, chiều tensor, sơ đồ kiến trúc, thiết kế chia tập dữ liệu, phép tính số học trong bảng/hình, thống kê và trích dẫn.
- **Kết xuất một file `index.html` độc lập gồm 3 phần đồng bộ**:
  1. **Phần 0 — Chuẩn bị & Giải mã Bản chất (2 cột đồng bộ highlight)**: Tóm lược ngắn gọn cho người ngoài ngành hiểu bản chất bài toán, kiểm chứng *Research Gap* có thực sự tồn tại hay không, cơ chế cốt lõi và đối chiếu thực tế với SOTA.
  2. **Phần A — Ma trận Soi chiếu 3 cột đồng bộ**: Cột 1 (toàn văn tiếng Anh có highlight theo mức độ, KaTeX, bảng biểu, ghi chú soi trực quan hình vẽ) | Cột 2 (câu hỏi "Tại sao?" & phản biện chuyên sâu) | Cột 3 (3 trạng thái đánh giá khả năng trả lời từ paper hiện tại, yêu cầu chỉnh sửa và hướng nghiên cứu mở rộng).
  3. **Phần B — Báo cáo Phản biện Học thuật chuẩn mẫu Word (Song ngữ VI / EN)**: Định dạng trang Word nộp tạp chí (`REVIEW VIE` / `REVIEW EN`) tách gọn với bảng điểm định lượng đèn giao thông (`1–4`, `Overall 1–10`, `Confidence 1–5`), tổng hợp Area Chair & đánh giá khả năng khắc phục (`Rebuttal Feasibility`), kèm nút nhảy chéo về bằng chứng Phần A, In/Xuất PDF và Copy Review sạch.
- **Kiểm soát thiên lệch & chống ảo giác**: Tích hợp quy trình tự kiểm chứng hoài nghi (`Skeptic Pass`), kiểm soát 5 thiên lệch nhận thức từ `AgentReview`, quy chuẩn hành văn tiếng Việt học thuật (`/vietnamese-academic-writing`) và tiếng Anh tự nhiên (`ACAD018`).
- **Phân định rõ tiêu chí chấm điểm & quyết định biên tập**: Quy định chi tiết từng bậc điểm và ranh giới rõ ràng giữa `Accept`, `Minor Revision`, `Major Revision`, `Reject` cùng `Major Comment` vs `Minor Comment`.

## Cấu trúc thư mục

```text
.
├── SKILL.md                             # Quy trình điều phối 5 giai đoạn & nguyên tắc cốt lõi
├── references/
│   ├── dl-audit-rubric.md               # Cấu trúc review, 4 góc nhìn DL, thang điểm & Major/Minor
│   ├── forensic-verification.md         # Hợp đồng bằng chứng, 5 kiểm soát thiên lệch, Skeptic Pass
│   └── academic-review-style.md         # Chuẩn văn phong /vietnamese-academic-writing & ACAD018
├── templates/
│   └── report-template.html             # Mẫu HTML/CSS/JS tĩnh 3 Tab (KaTeX, SVG nối cột, mẫu Word)
└── README.md
```

## Cài đặt & Sử dụng trong Antigravity

### Cài đặt toàn cục (Global Skill — dùng cho mọi dự án)
Clone trực tiếp repository này vào thư mục skill toàn cục:
- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/dangnk146/paper-review.git "$env:USERPROFILE\.gemini\config\skills\dl-paper-review"
  ```
- **macOS / Linux**:
  ```bash
  git clone https://github.com/dangnk146/paper-review.git ~/.gemini/config/skills/dl-paper-review
  ```

### Cài đặt riêng cho một dự án (Workspace Skill)
Clone trực tiếp vào thư mục `.agents/skills/dl-paper-review` trong workspace của bạn:
```bash
git clone https://github.com/dangnk146/paper-review.git .agents/skills/dl-paper-review
```

### Cách kích hoạt
Cung cấp đường dẫn file PDF/DOCX bài báo Deep Learning và yêu cầu:
> *"Dùng skill `dl-paper-review` phân tích và phản biện bài báo `@paper.pdf`, xuất ra `index.html`."*

## Tài liệu tham khảo ý tưởng
Các cơ chế chấm điểm, kiểm chứng hoài nghi và kiểm soát thiên lệch được nghiên cứu và tổng hợp từ:
- `SakanaAI/AI-Scientist`
- `Ahren09/AgentReview` (EMNLP 2024 Oral)
- `zhu-minjun/Researcher` (DeepReviewer / CycleReviewer)
- `mayankmankhand/llm-peer-review`
- `richard-kim-79/archora-skills`
