# Hệ thống Mô phỏng Đa tác tử Tích hợp Đa mô hình Tương tác Hỗ trợ Cảnh báo Lây lan Dịch tả Lợn Châu Phi (ASF) Giữa các Chuồng nuôi trên Nền tảng Điện toán Đám mây

> **Multi-Pen African Swine Fever (ASF) Agent-Based Simulation & Precision Livestock Farming (PLF) Early Warning System on GAMA Platform**

[![Platform](https://img.shields.io/badge/Platform-GAMA%201.9%2B%20%7C%202.x-blue)](https://gama-platform.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB)](https://www.python.org/)
[![Model](https://img.shields.io/badge/Epidemiology-SEIR%20%28Gamma%20k%3D16%29-red)](#1-tổng-quan-hệ-thống)
[![Deployment](https://img.shields.io/badge/Deploy-Desktop%20GUI%20%7C%20Headless%20%7C%20Docker%20Cloud-success)](#5-triển-khai-deploy-và-chạy-thực-nghiệm-tự-động-headless--cloud)

---

## Thông tin Đồ án Tốt nghiệp

- **Tên đề tài:** *Nghiên cứu và xây dựng hệ thống mô phỏng đa tác tử tích hợp đa mô hình tương tác hỗ trợ cảnh báo lây lan dịch bệnh giữa các chuồng nuôi trên nền tảng điện toán đám mây*
- **Sinh viên thực hiện:** Phạm Gia Bách — Lớp QH-2022-I/CQ-I-CN.
- **Giảng viên hướng dẫn:** PGS.TS. Phạm Mạnh Linh
- **Giảng viên đồng hướng dẫn:** TS. Nguyễn Xuân Trường
- **Đơn vị đào tạo:** Khoa Công nghệ Thông tin, Trường Đại học Công nghệ — Đại học Quốc gia Hà Nội (UET-VNU)

---

## 1. Tổng quan Hệ thống

Dự án xây dựng mô hình mô phỏng đa tác tử (ABM) hai lớp (**`TwoLayerFarm`**) trên nền tảng **GAMA Platform**, tích hợp đồng thời ba mô-đun tương tác nhằm đánh giá cơ chế lây lan **Dịch tả Lợn Châu Phi (African Swine Fever — ASF)** ở quy mô nhiều ô chuồng và lượng hóa hiệu quả các biện pháp an toàn sinh học kết hợp cảnh báo sớm bằng công nghệ **Chăn nuôi Chính xác (Precision Livestock Farming — PLF)**:

1. **Mô-đun Dịch tễ học ASF mở rộng (SEIR theo 4 kênh lây truyền nhân quả):**
   - Chu kỳ trạng thái cá thể lợn: $S$ (Cảm nhiễm) $\to E$ (Ủ bệnh, trung bình 4 ngày) $\to I$ (Truyền nhiễm, trung bình 5 ngày) $\to R$ (Hồi phục, miễn dịch 365 ngày) hoặc $R_m$ (Loại thải/Chết, tỷ lệ tử vong $u = 0{,}95$).
   - Sử dụng **phân phối Gamma tham số hình dạng nguyên ($k = 16$)** cho thời kỳ ủ bệnh và truyền nhiễm (tránh sai lệch đánh giá thấp $R_0$ của phân phối mũ $k = 1$), đồng thời hỗ trợ chuyển về $k = 1$ để đối chiếu nghiệm giải tích ODE SEIR.
   - Tách bạch hoàn toàn **4 kênh lây truyền nhân quả** bất biến theo bước thời gian $\Delta t$:
     - `direct`: Lây trực tiếp giữa các cá thể trong cùng một ô chuồng ($\beta_{\text{within}} = 1{,}05\text{ ngày}^{-1}$).
     - `wall`: Lây qua hàng rào nan sắt giữa hai ô chuồng liền kề cùng dãy ($\beta_{\text{between}} = 0{,}46\text{ ngày}^{-1}$).
     - `farmer`: Lây gián tiếp qua **vật trung gian truyền bệnh cơ học (fomite)** trên trang phục, ủng, dụng cụ của tác tử người chăn nuôi.
     - `env`: Lây qua ổ chứa mầm bệnh tồn lưu trong môi trường/máng ăn của ô chuồng ($\beta_{\text{env}} = 0{,}12\text{ ngày}^{-1}$).
2. **Mô-đun Tác tử Người chăn nuôi (`Farmer` — Vật trung gian cơ học fomite):**
   - Biến tải lượng mầm bệnh liên tục $V_f \in [0, 1]$, hấp phụ khi chăm sóc chuồng nhiễm bệnh ($p_{\text{pickup}}$), phát tán sang chuồng sạch ($p_{\text{drop}}$), suy giảm cơ học qua từng lần chuyển chuồng ($\lambda_f$) và khử trùng theo xác suất tuân thủ $c_{\text{bio}}$ với hiệu lực $\eta_{\text{disinf}} = 0{,}90$.
   - Hỗ trợ **5 chính sách di chuyển**: `none`, `serpentine` (zíc-zắc toàn trại), `random` (ngẫu nhiên), `zoned` (phân vùng nhân công cố định) và `biosecurity_ordered` (sạch trước – bệnh sau).
3. **Mô-đun Sinh lý Dinh dưỡng PLF & Cảnh báo sớm (`plf_dfi`):**
   - Liên kết trạng thái dịch tễ với lượng thức ăn tiêu thụ hàng ngày (*Daily Feed Intake — DFI*) của từng cá thể lợn.
   - So sánh cơ chế cảnh báo sớm khi DFI toàn ô chuồng sụt giảm vượt ngưỡng (`plf_dfi`, mặc định 15%) với cơ chế phát hiện lâm sàng dựa trên số ca tử vong (`mortality`), tự động kích hoạt cách ly ô chuồng và khóa kênh vách ngăn.

---

## 2. Cấu trúc Repository

Repository được tổ chức gọn gàng theo chuẩn quy định của Trường Đại học Công nghệ — ĐHQGHN:

```text
.
├── README.md                              # Tài liệu hướng dẫn cài đặt, triển khai, chạy code và demo (file này)
├── requirements.txt                       # Các thư viện Python phục vụ Headless batch & phân tích thống kê
├── src/                                   # Mã nguồn chương trình mô phỏng (GAMA / GAML)
│   ├── models/
│   │   ├── two-layer-farm.gaml            # Mô hình chính hai lớp (GUI TwoLayerFarm & Headless TwoLayerFarmHeadless)
│   │   ├── asf-pig-base.gaml              # Tác tử lợn cơ sở tích hợp SEIR, tăng trưởng & dinh dưỡng DFI/CFI
│   │   ├── config.gaml                    # Cấu hình kích thước môi trường & vùng ăn/nghỉ trong ô chuồng
│   │   └── trough.gaml                    # Tác tử máng ăn cơ sở
│   └── includes/
│       └── images/                        # Tài nguyên hình ảnh hiển thị 2D/OpenGL (chuồng, lợn theo trạng thái, người chăn nuôi)
├── experiments/                           # Bộ công cụ tự động hóa thực nghiệm Headless, thống kê & sinh biểu đồ
│   ├── gama_runner.py                     # Điều phối chạy song song nhiều JVM GAMA Headless cô lập (-hpc 1/JVM)
│   ├── run_exp01_verification.py          # EXP-01: Bộ 7 bài kiểm chứng hình thức (biên, ODE, R0, vách ngăn, bất biến dt, đa ổ dịch)
│   ├── run_experiments.py                 # Chạy tự động EXP-02, EXP-03, EXP-04 (LHS-PRCC), EXP-05 (CRN + Robustness)
│   ├── run_supplementary_exp.py           # Chạy bổ sung chiến lược B4 (EXP-05) và yếu tố vận hành/quy mô (EXP-04B)
│   ├── analyze_experiments.py             # Tính thống kê phi tham số (KW, Wilcoxon-Holm, Friedman, Cliff's delta, PRCC)
│   ├── analyze_thesis_full.py             # Tổng hợp bảng số liệu đầy đủ & xuất biểu đồ 300 DPI
│   └── paper_outputs/                     # Kết quả tổng hợp (bảng CSV, báo cáo Markdown và biểu đồ 300 DPI)
└── references/                            # Tài liệu tham khảo và bài báo khoa học (PDF) của đồ án
    └── README.md                          # Mục lục đầy đủ 31 tài liệu tham khảo (kèm DOI, PMC/HAL và tên file PDF)
```

> **Lưu ý về cấu trúc `/src`:** Bốn tệp GAML lõi (`two-layer-farm.gaml`, `asf-pig-base.gaml`, `config.gaml`, `trough.gaml`) cùng thư mục `src/includes/images/` là toàn bộ mã nguồn GAML cần thiết để biên dịch và chạy trực tiếp trên GAMA Platform. Thư mục `experiments/` chứa bộ script Python gọi mô hình từ `src/models/two-layer-farm.gaml` để tái lập toàn bộ chiến dịch thực nghiệm Headless (được giữ tách riêng theo đúng đường dẫn tương đối của `gama_runner.py`).

---

## 3. Yêu cầu Hệ thống và Cài đặt Môi trường

### 3.1. Phần mềm yêu cầu

| Thành phần | Phiên bản khuyến nghị | Mục đích sử dụng |
|---|---|---|
| **GAMA Platform** | `1.9.3` hoặc `2.0+` (bản Desktop kèm JDK) | Chạy mô phỏng trực quan 2 lớp (`TwoLayerFarm`) và thực thi Headless |
| **Java (JDK)** | Java `17` hoặc `21` (đã tích hợp sẵn trong GAMA Desktop) | Chạy JVM của GAMA Headless |
| **Python** | `3.10` trở lên | Điều phối batch Headless, phân tích thống kê và vẽ biểu đồ 300 DPI |
| **Docker** *(tùy chọn)* | `24.0+` | Triển khai GAMA Headless Server trên máy chủ Linux / OpenStack Cloud |
| **Phần cứng khuyến nghị** | CPU ≥ 4 nhân, RAM ≥ 8 GB (≥ 16 GB nếu chạy song song `--hpc 6`) | Mỗi worker GAMA Headless cấp phát mặc định `-Xmx2048m` |

### 3.2. Bước 1 — Tải mã nguồn về máy

```bash
git clone https://github.com/bachbanhbach/multi-pen-asf-abm-simulation.git
cd multi-pen-asf-abm-simulation
```

### 3.3. Bước 2 — Cài đặt GAMA Platform

1. Tải bản cài đặt **GAMA Platform (With JDK)** phù hợp hệ điều hành tại trang chủ chính thức: [https://gama-platform.org/download](https://gama-platform.org/download).
2. Giải nén/cài đặt GAMA vào một thư mục không chứa dấu cách hoặc ký tự có dấu (ví dụ: `D:\GAMA Desktop\Gama` trên Windows hoặc `/opt/gama-platform` trên Linux).

### 3.4. Bước 3 — Cài đặt môi trường Python (cho chế độ Headless & phân tích số liệu)

**Trên Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

**Trên Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 3.5. Bước 4 — Cấu hình đường dẫn GAMA cho bộ script Headless

Bạn có thể chỉ định thư mục cài đặt GAMA bằng biến môi trường `GAMA_ROOT` (khuyên dùng, không cần sửa mã nguồn):

```powershell
# Windows (PowerShell)
$env:GAMA_ROOT = "D:\GAMA Desktop\Gama"
```
```bash
# Linux / macOS
export GAMA_ROOT="/opt/gama-platform"
```

Hoặc chỉnh trực tiếp giá trị mặc định của `DEFAULT_GAMA_ROOT` trong tệp `experiments/gama_runner.py` (dòng 20).
*(Thư mục này cần chứa tệp `GAMA.ini`, thư mục `plugins/`, `headless/configuration/` và `jdk/bin/java`.)*

---

## 4. Hướng dẫn Chạy thử và Demo Trực quan (GAMA Desktop GUI)

### 4.1. Khởi chạy mô hình trên GAMA Desktop

1. Mở ứng dụng **GAMA Platform**.
2. Chọn **File → Import → General → Existing Projects into Workspace** (hoặc tạo một **User Model Project** mới rồi trỏ tới thư mục `src/` của repository này).
3. Trong cây thư mục bên trái (*Navigator*), mở tệp:
   ```text
   src/models/two-layer-farm.gaml
   ```
4. Nhấn nút màu xanh **`TwoLayerFarm`** ở thanh công cụ phía trên để khởi chạy giao diện tương tác hai lớp.
5. **Thao tác trên giao diện:**
   - **Cột tham số bên trái:** Hiệu chỉnh quy mô trang trại (`1. Farm Setup`), tham số dịch tễ ASF (`2. ASF Epidemiology`), chính sách người chăn nuôi & cảnh báo sớm (`3. Human & Biosecurity`), công tắc 4 kênh lây truyền (`4. Pathways & Export`). Sau khi thay đổi quy mô chuồng hoặc ổ dịch khởi phát, nhấn nút **`Set Configuration`** để tái khởi tạo trang trại, rồi nhấn **Play (`▶`)** để chạy mô phỏng.
   - **Khung `Farm Overview` (Lớp 1 — Toàn trại):** Hiển thị lưới ô chuồng, vách ngăn nan sắt (đổi màu đỏ khi có nguy cơ lây lan, xanh dương khi đã cách ly), tác tử người chăn nuôi (vòng xanh = sạch, vòng đỏ kèm tải lượng `Vf` = đang mang mầm bệnh) và bảng thống kê nhanh góc trên bên trái. **Click trực tiếp vào bất kỳ ô chuồng nào** (hoặc thay đổi `Inspect Pen ID`) để phóng to ô chuồng đó.
   - **Khung `Pig Pen Detail` (Lớp 2 — Chi tiết ô chuồng):** Hiển thị từng cá thể lợn đổi màu theo trạng thái SEIR (`Trắng/Hồng`: $S$, `Vàng`: $E$, `Đỏ`: $I$, `Xanh lá`: $R$, cá thể chết $R_m$ được thu gom theo chu kỳ), máng ăn (đổi sang cam khi tải lượng môi trường `EnvLoad >= 0.05`) và bảng chi tiết trạng thái chuồng.
   - **6 Biểu đồ thời gian thực bên phải:** Trọng lượng trung bình từng chuồng (`AvgWeightPerPen`), tích lũy ăn & tăng trọng từng con trong chuồng đang xem (`SelectedPenStats`), tín hiệu cảnh báo sụt giảm ăn (`PLF DFI Monitor`), DFI cá thể gốc (`DFIPig0`), tiến triển dịch toàn trại (`SEIR Epidemic`) và đóng góp nhân quả theo 4 kênh lây truyền (`Pathway Attribution`).

### 4.2. Năm kịch bản Demo tiêu biểu (khuyến nghị khi trình diễn trước Hội đồng)

Để minh họa đầy đủ tính đúng đắn, khả năng mô phỏng đa kênh và hiệu quả cảnh báo sớm của hệ thống chỉ trong **5–10 phút**, hãy chạy lần lượt 5 kịch bản tiêu biểu sau trên experiment **`TwoLayerFarm`** (sau khi chỉnh tham số, bấm **`Set Configuration`** rồi **`▶`**):

| # | Kịch bản Demo (Tương ứng Thực nghiệm) | Tham số cần thiết lập trên giao diện | Kết quả trực quan kỳ vọng để kiểm chứng |
|---|---|---|---|
| **Demo 1** | **Kiểm chứng vách ngăn & không rò rỉ chéo dãy** *(EXP-01 — T4)* | `Number of Pens = 10`, `Pens per Row = 5`, `Initial Infected Pens = "1"`, `Enable Human Pathway = false`, `Enable Env Pathway = false` | Dịch lan tuần tự qua vách ngăn nan sắt hết Hàng 1 (Chuồng 1→5); toàn bộ Hàng 2 (Chuồng 6→10) sạch tuyệt đối (`0` ca nhiễm), khẳng định hành lang ngăn cách chuẩn xác. |
| **Demo 2** | **Lây lan chéo dãy qua fomite Người chăn nuôi** *(EXP-02 — S2)* | `Number of Pens = 20`, `Pens per Row = 5`, `Initial Infected Pens = "1"`, `Number of Farmers = 2`, `Farmer Movement Policy = "serpentine"`, `Disinfection Compliance = 0.0`, bật cả 4 kênh | Tác tử `Farmer` đi vào Chuồng 1 lập tức hiện vòng đỏ (`Vf > 0`) và phát tán mầm bệnh vượt hành lang sang các dãy khác; biểu đồ `Pathway Attribution` ghi nhận đóng góp rõ rệt của kênh `Farmer Fomite`; dịch phủ 100% chuồng. |
| **Demo 3** | **Hiệu quả Phân vùng nhân công cố định** *(EXP-02 — S3)* | Giữ nguyên Demo 2, chỉ đổi `Farmer Movement Policy = "zoned"` (`Number of Farmers = 2`, `Disinfection Compliance = 0.0`) | Hai người chăn nuôi phụ trách 2 phân khu độc lập; dịch bị khóa cứng ở đúng nửa trang trại khởi phát (**10/20 chuồng = 50%**), nửa còn lại hoàn toàn sạch suốt 60 ngày dù không khử trùng. |
| **Demo 4** | **Cảnh báo sớm PLF-DFI tự động cách ly** *(EXP-05 — B5b)* | `Number of Pens = 25`, `Pens per Row = 5`, `Initial Infected Pens = "1"`, `Early Detection Mode = "plf_dfi"`, `PLF DFI Drop Threshold = 0.15`, `Inspect Pen ID = 1` | Theo dõi `PLF DFI Monitor`: đường *Actual Pen DFI* tách xuống dưới *Expected Target DFI* vượt 15% ngay quanh Ngày 7–8 (sớm hơn trung bình ~1,77 ngày so với phát hiện theo ca chết); Chuồng 1 tự động chuyển trạng thái `ISOLATED` với viền và vách ngăn màu xanh dương. |
| **Demo 5** | **Phòng thủ đa lớp tối ưu trên đa ổ dịch đồng thời** *(EXP-05 — B6b)* | `Number of Pens = 25`, `Pens per Row = 5`, `Initial Infected Pens = "2, 19"`, `Number of Farmers = 2`, `Farmer Movement Policy = "zoned"`, `Disinfection Compliance = 0.85`, `Early Detection Mode = "plf_dfi"` (ngưỡng `0.15`) | Mô phỏng tình huống thử thách 2 ổ dịch cùng lúc tại Chuồng 2 và Chuồng 19: hệ thống cách ly sớm và khoanh vùng hoàn toàn trong Hàng 1 & Hàng 4 (**10/25 chuồng**), bảo vệ an toàn tuyệt đối **15/25 chuồng còn lại (300 con lợn khỏe mạnh)** tới hết chu kỳ 60 ngày. |

---

## 5. Triển khai (Deploy) và Chạy Thực nghiệm Tự động (Headless & Cloud)

### 5.1. Chạy thực nghiệm Headless đa luồng trên máy cục bộ (Local Batch)

Hệ thống sử dụng cơ chế phân mảnh công việc (*round-robin sharding*) chạy nhiều tiến trình JVM GAMA Headless cô lập hoàn toàn (`-hpc 1` trên mỗi worker với workspace OSGi riêng) qua `experiments/gama_runner.py`, giúp loại bỏ deadlock đa luồng của Eclipse/GAMA và hỗ trợ **tự động chạy tiếp (auto-resume)** bằng cách bỏ qua các lượt đã xuất xong tệp `_summary.csv`.

*(Đảm bảo đã kích hoạt môi trường ảo `.venv` và đang đứng ở thư mục gốc của repository.)*

#### Bước 1 — Chạy bộ kiểm chứng hình thức `EXP-01` (7 bài kiểm định tự động)
```bash
python experiments/run_exp01_verification.py --reps 20 --hpc 4
```
- **Đầu ra:** `experiments/results/EXP01/exp01_verification_report.md` và biểu đồ 300 DPI `experiments/results/EXP01/exp01_verification_plot.png`.
- *(Chỉ phân tích lại từ CSV đã có mà không chạy lại GAMA: thêm cờ `--skip-run`.)*

#### Bước 2 — Chạy chiến dịch thực nghiệm chính `EXP-02`, `EXP-03`, `EXP-04`, `EXP-05`
```bash
# Chạy toàn bộ 4 thí nghiệm theo cấu hình Đồ án (~1.300 lượt, ~10-15 phút trên CPU 6 nhân)
python experiments/run_experiments.py --exp ALL --profile thesis --hpc 6

# Hoặc chạy riêng từng thí nghiệm cụ thể
python experiments/run_experiments.py --exp EXP02 --profile thesis --hpc 6
python experiments/run_experiments.py --exp EXP03 --profile thesis --hpc 6
python experiments/run_experiments.py --exp EXP04 --profile thesis --hpc 6
python experiments/run_experiments.py --exp EXP05 --profile thesis --hpc 6
```
- **Chế độ mở rộng cho máy chủ Cloud / bài báo khoa học (`--profile paper`, ~4.550 lượt chạy):**
  ```bash
  python experiments/run_experiments.py --exp ALL --profile paper --hpc 16
  ```
- *(Để ghi đè chạy lại từ đầu kể cả các lượt đã có CSV, thêm cờ `--force`.)*

#### Bước 3 — Chạy nhóm thí nghiệm bổ sung `EXP-05 (B4)` & `EXP-04B` (yếu tố vận hành/mật độ/quy mô — 520 lượt)
```bash
python experiments/run_supplementary_exp.py --hpc 6
```

#### Bước 4 — Phân tích thống kê và xuất bảng số liệu / biểu đồ 300 DPI
```bash
# Tổng hợp đầy đủ toàn bộ bảng thống kê (EXP-02, EXP-03, EXP-04, EXP-04B, EXP-05) và xuất biểu đồ 300 DPI
python experiments/analyze_thesis_full.py
```
- **Đầu ra:** 5 bảng CSV tổng hợp (`experiments/paper_outputs/tables/`), báo cáo tổng hợp duy nhất (`experiments/paper_outputs/thesis_full_metrics_report.md`) và toàn bộ 7 biểu đồ 300 DPI (`experiments/paper_outputs/figures/`).
- *(Lưu ý: Dữ liệu CSV thô theo từng seed chạy trong `experiments/results/EXP*/csv/` được loại trừ khỏi Git qua `.gitignore`; xem thêm [experiments/results/README.md](experiments/results/README.md).)*

---

### 5.2. Triển khai GAMA Headless Server trên Điện toán Đám mây (Linux / OpenStack / Docker)

Mô hình `TwoLayerFarmHeadless` tương thích hoàn toàn với môi trường máy chủ Linux / máy ảo OpenStack Cloud thông qua container Docker chính thức `gamaplatform/gama`.

#### Bước 1 — Cài đặt Docker và tải mã nguồn trên máy ảo Linux (Ubuntu)
```bash
sudo apt update
sudo apt install -y docker.io git
sudo systemctl enable --now docker

sudo mkdir -p /opt/gama-models
sudo chown $USER:$USER /opt/gama-models
git clone https://github.com/bachbanhbach/multi-pen-asf-abm-simulation.git /opt/gama-models/asf-simulation
```

#### Bước 2 — Chế độ A: Khởi chạy GAMA Headless Server qua WebSocket (cổng 6868)
```bash
# Mở cổng 6868 trên tường lửa
sudo ufw allow 6868/tcp

# Khởi chạy container GAMA Headless Server mount thư mục mã nguồn
sudo docker run -d --name gama-asf-server \
  -p 6868:6868 \
  -v /opt/gama-models/asf-simulation:/workspace \
  gamaplatform/gama:latest \
  -socket 6868

# Theo dõi log máy chủ
docker logs -f gama-asf-server
```

#### Bước 3 — Chế độ B: Thực thi kế hoạch thí nghiệm XML Headless trực tiếp trong Docker (Batch trên Cloud)
```bash
sudo docker run --rm \
  -v /opt/gama-models/asf-simulation:/workspace \
  gamaplatform/gama:latest \
  -hpc 4 /workspace/experiments/results/EXP02/_work/worker_0/experiment_plan.xml /workspace/experiments/output_cloud
```

---

## 6. Tóm tắt Kết quả Thực nghiệm Chính

Toàn bộ kết quả dưới đây được tổng hợp trực tiếp từ hệ thống trên hơn **1.975 lượt chạy mô phỏng** (`EXP-01` đến `EXP-05` và `EXP-04B`):

| Thí nghiệm | Mục tiêu nghiên cứu | Kết quả định lượng nổi bật |
|---|---|---|
| **EXP-01** *(155 lượt)* | Kiểm chứng hình thức mô hình (7 tiêu chí) | **Đạt 7/7 tiêu chí**: Sai số bảo toàn quần thể = `0`; khử trùng hoàn hảo chặn `100%` lây chéo; đối chiếu ODE SEIR đạt NRMSE tối đa **`2,44%`**; hệ số $R_0$ thực nghiệm đạt **`4,15`** (nằm gọn trong khoảng y văn `[2,8; 5,0]`); bất biến bước thời gian $\Delta t \in \{1, 15, 60\}$ phút (Kruskal–Wallis $p = 0,9227$). |
| **EXP-02** *(270 lượt)* | Tác động hành vi & khử trùng người chăn nuôi (20 chuồng) | Không có người (`S0`): dịch chỉ lan `25,0%` chuồng (1 dãy). Có người zíc-zắc/ngẫu nhiên không khử trùng (`S1/S2`): lan **`100,0%`** chuồng ($p < 0,0001$, Cliff's $\delta = +1,00$). Phân vùng 2 người (`S3`): khóa cứng còn **`50,0%`**. Nâng tuân thủ khử trùng lên $c_{\text{bio}} = 0,95$: giảm còn **`35,0%`**. |
| **EXP-03** *(300 lượt)* | Phân rã 4 kênh lây truyền & hiệu ứng hợp lực | Trên trang trại 25 chuồng, kênh fomite người chăn nuôi chỉ trực tiếp gây **`3,3%`** tổng số cá thể nhiễm, nhưng là tác nhân **kích hoạt tới `22,3%`** các ổ dịch ô chuồng thứ cấp, khuếch đại quy mô dịch từ `20,0%` (chỉ trực tiếp + vách ngăn) lên **`84,7%`** (đủ 4 kênh). |
| **EXP-04 & 04B** *(750 lượt)* | Phân tích độ nhạy toàn cục LHS–PRCC & yếu tố vận hành | Hai yếu tố có tác động mạnh nhất đến quy mô bùng phát là **tuân thủ khử trùng** ($\text{PRCC} = -0,9007, p_{\text{FDR}} < 0,0001$) và **suy giảm fomite qua bước chuyển chuồng** ($\text{PRCC} = -0,7179$), vượt xa các tham số sinh học nội tại. |
| **EXP-05** *(500 lượt)* | So sánh chiến lược phòng thủ & cảnh báo sớm PLF-DFI (25 chuồng) | Cảnh báo sớm **`plf_dfi`** phát hiện ổ dịch sớm hơn trung bình **`+1,77 ngày`** so với phát hiện theo ca chết. Chiến lược phòng thủ đa lớp tối ưu (**`B6b`**: Phân vùng + Khử trùng $c_{\text{bio}} = 0,85$ + PLF-DFI) giảm **`78,0%`** ca nhiễm, **`78,5%`** tử vong, khoanh vùng gọn $\le 5$ chuồng ở **`90,0%`** kịch bản và đạt độ bền vững **`100,0%`** qua 40 kịch bản bất định LHS. |

### Một số biểu đồ kết quả tiêu biểu

![Phân rã đóng góp 4 kênh lây truyền EXP-03](experiments/paper_outputs/figures/fig6_pathway_attribution_exp03.png)

![So sánh hiệu quả và độ bền vững các chiến lược can thiệp EXP-05](experiments/paper_outputs/figures/fig8_biosecurity_interventions_exp05.png)

---

## 7. Tài liệu Tham khảo

Danh mục đầy đủ **31 tài liệu tham khảo** (gồm các bài báo khoa học về dịch tễ học ASF, mô hình hóa đa tác tử GAMA, chăn nuôi chính xác PLF, phân tích độ nhạy LHS–PRCC và thống kê phi tham số) cùng các tệp PDF truy cập mở được lưu trữ và lập chỉ mục chi tiết tại thư mục [`references/`](references/README.md).
