# Day 21 · DMS Annotation & Quality Lab — Nhóm `day21-g01`

Thư mục nộp bài của nhóm `day21-g01` (`driver_id=drv-g01`) cho bài lab gán nhãn và kiểm tra chất lượng dữ liệu Driver Monitoring System (DMS).

## Phiên bản công cụ & tài liệu

- **Công cụ gán nhãn:** CVAT `2.74.1` (Docker local)
- **Toolkit:** `dms_lab 1.1.0`
- **Guideline & Schema:** `dms-lab-v1.1` (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`)

## Bảng đóng góp thành viên

| Thành viên | Họ tên | MSSV | Vai trò | Đóng góp |
|---|---|---|---|---|
| A (`tinhne`) | Lê Văn Trung Tính | 2A202603145 | Annotator `c1` & Data Engineer | Gán nhãn `g01-c1` (video state/event + 4 ảnh landmark gồm ảnh thật `g01-c1r`); gom đủ 8 ZIP (6 ZIP chính + 2 ZIP overlap), khử PII trong `annotations.xml`, chạy `normalize`, `check`, `compare`, `qc` và đóng gói `submission/`. |
| B (`ThachDuc123`) | Thạch Trung Đức | 2A202603141 | Annotator `c2`, Overlap Annotator `c1-r2` & QC | Gán nhãn `g01-c2` (video `simulated_gray` + 4 ảnh landmark gồm ảnh thật `g01-c2r`); gán độc lập bản overlap `g01-c1-r2` (video `g01-c1` + 3 ảnh tổng hợp); chuẩn bị và điền phiếu `qc/qc_form.csv`. |
| C (`quangthang311`) | Đinh Quang Thắng | 2A202603152 | Annotator `c3`, Reviewer/Adjudicator & Report | Gán nhãn `g01-c3` (video state/event + 4 ảnh landmark gồm ảnh thật `g01-c3r`); đối chiếu flag trên CVAT để ghi `qc/review_log.csv`, phân xử bất đồng giữa `c1` và `c1-r2`, soạn `submission/README.md` và `submission/report.md`. |

## Quy trình lệnh chạy lại (Reproducible Commands)

Tất cả lệnh dưới đây chạy từ thư mục gốc repo sau khi giải nén gói `day21-g01` vào `data/` và cấu hình `.env` cục bộ.

### 1. Kiểm tra dữ liệu đầu vào & kết nối CVAT

```bash
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
```

### 2. Tạo task trên CVAT (dry-run trước, rồi `--apply`)

```bash
# Kiểm tra danh sách task (dry-run)
python -m dms_lab create-tasks --clips c1
python -m dms_lab create-tasks --clips c2
python -m dms_lab create-tasks --clips c3
python -m dms_lab create-tasks --clips c1 --replica 2

# Tạo task trên CVAT của từng thành viên
python -m dms_lab create-tasks --clips c1 --apply              # Thành viên A: day21-g01-state-g01-c1 + day21-g01-landmark-g01-c1 (4 ảnh)
python -m dms_lab create-tasks --clips c2 --apply              # Thành viên B: day21-g01-state-g01-c2 + day21-g01-landmark-g01-c2 (4 ảnh)
python -m dms_lab create-tasks --clips c3 --apply              # Thành viên C: day21-g01-state-g01-c3 + day21-g01-landmark-g01-c3 (4 ảnh)
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # Thành viên B (độc lập): ...-c1-r2 (video + 3 ảnh tổng hợp)
```

### 3. Xuất nhãn annotations-only, chuẩn hóa & kiểm tra lượt 1 (`before`)

```bash
# Mỗi annotator xuất 2 ZIP annotations-only trên máy mình rồi gửi cho Data Engineer
python -m dms_lab export --out exports/before

# Data Engineer gom đủ 6 ZIP vào exports/before/ (đã khử PII trong annotations.xml) rồi chạy:
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

### 4. Sửa nhãn theo review, xuất lại & kiểm tra lượt 2 (`after`)

```bash
# Sau khi đối chiếu reports/before/report.html và ghi qc/review_log.csv,
# từng annotator sửa trên CVAT và xuất lại 6 ZIP vào exports/after/
python -m dms_lab export --out exports/after

# Data Engineer gom đủ 6 ZIP mới (đã khử PII) rồi chạy:
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
```

### 5. Xuất bản overlap `c1-r2` & đo đồng thuận (`compare --intersect`)

```bash
# Thành viên B xuất 2 ZIP của bản gán độc lập c1-r2
python -m dms_lab export --replica 2 --out exports/overlap

# Data Engineer chuẩn hóa bản overlap và đo đồng thuận trên phần giao với work/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

### 6. Tạo phiếu QC & ra quyết định `Release / Hold / Rework`

```bash
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

## Cấu trúc thư mục `submission/`

- `manifest/`: `clips.csv`, `frame_map.csv` sao chép nguyên trạng từ gói `day21-g01`.
- `exports/before/`, `exports/after/`, `exports/overlap/`: các tệp ZIP annotations-only đã làm sạch PII (`<owner>` / `<assignee>`).
- `normalized/`: kết quả chuẩn hóa từ `exports/after/` (`states.csv`, `events.csv`, `landmarks.csv`, `faces.csv`, ...).
- `qc/`: báo cáo `before/` và `after/` (`issues.csv`, `summary.json`, `report.html`), `review_log.csv`, `agreement.json`, `qc_form.csv`, `qc_summary.json`.
- `report.md`: báo cáo chi tiết ca khó, số liệu QC trước/sau, phân xử bất đồng và phân tích hạn chế.

> Lưu ý bảo mật & bản quyền: Không đưa ảnh/video (`data/prepared/`), `.env`, hay email cá nhân vào `submission/`.
