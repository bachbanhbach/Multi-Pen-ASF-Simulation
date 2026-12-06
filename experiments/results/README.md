# Thư mục Kết quả Thực nghiệm Thô (`experiments/results/`)

Thư mục này lưu cấu hình thực nghiệm (`manifest.json`), ma trận thiết kế lấy mẫu Latin Hypercube (`EXP04/lhs_design_matrix.csv`) và báo cáo kiểm chứng hình thức `EXP-01`.

## Lưu ý về dữ liệu CSV thô (`.gitignore`)

Các thư mục con `EXP*/csv/` (tổng cộng **6.045 tệp CSV thô** theo từng seed chạy mô phỏng, dung lượng ~40,8 MB) và các thư mục tạm chạy JVM (`_work*/`, `_gama_conf/`, `_gama_ws/`) **được loại trừ chủ động qua `.gitignore`** để giữ kho lưu trữ GitHub gọn nhẹ.

- **Xem toàn bộ bảng số liệu tổng hợp & biểu đồ 300 DPI:** Mở thư mục [`../paper_outputs/`](../paper_outputs/thesis_full_metrics_report.md).
- **Tái tạo đầy đủ dữ liệu CSV thô trên máy cục bộ:** Chạy lần lượt các lệnh từ thư mục gốc repository:
  ```bash
  python experiments/run_exp01_verification.py --reps 20 --hpc 4
  python experiments/run_experiments.py --exp ALL --profile thesis --hpc 6
  python experiments/run_supplementary_exp.py --hpc 6
  python experiments/analyze_thesis_full.py
  ```

## Thành phần các thư mục con

| Thư mục | Nội dung lưu trong Git | Dữ liệu thô tái tạo cục bộ (`csv/`) |
|---|---|---|
| `EXP01/` | `exp01_verification_report.md`, `exp01_verification_plot.png` | 155 lượt chạy × 3 CSV = 465 tệp |
| `EXP02/` | `manifest.json` (9 kịch bản hành vi & khử trùng × 30 CRN) | 270 lượt chạy × 3 CSV = 810 tệp |
| `EXP03/` | `manifest.json` (5 cấu hình phân rã kênh × 2 quy mô × 30 CRN) | 300 lượt chạy × 3 CSV = 900 tệp |
| `EXP04/` | `manifest.json`, `lhs_design_matrix.csv` (100 vector LHS × 3) | 300 lượt chạy × 3 CSV = 900 tệp |
| `EXP04B/` | `manifest.json` (15 kịch bản mật độ, tần suất, quy mô × 30 CRN) | 450 lượt chạy × 3 CSV = 1.350 tệp |
| `EXP05/` | `manifest.json` (10 chiến lược B0–B6 × 30 CRN + Robustness LHS) | 500 lượt chạy × 3 CSV = 1.620 tệp |
