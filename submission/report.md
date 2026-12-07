# Báo cáo Lab Day 21 · DMS Annotation & Quality Control — Nhóm `day21-g01`

**Thông tin gói:** `day21-g01` · **Driver ID:** `drv-g01` · **Guideline:** `dms-lab-v1.1` · **Công cụ:** CVAT `2.74.1`, `dms_lab 1.1.0`

---

## 1. Nguồn dữ liệu, quyền sử dụng & phạm vi gói `day21-g01`

Gói `day21-g01` gồm 3 clip video buồng lái tổng hợp (mỗi clip 16 giây, 480 frame @ 30 fps CFR, `source_start_pts=0`, `source_end_pts=479`), 9 ảnh landmark tổng hợp trích từ các clip trên và 3 ảnh khuôn mặt người thật từ tập LaPa (tổng cộng 6 mục trong `manifest/clips.csv`):

| `clip_id` | `modality` | Kịch bản (`scenario_tags`) | Kích thước & Thời lượng | `license_id` / `permission_ref` | Ảnh landmark thuộc task (`face_uid`) |
|---|---|---|---|---|---|
| `g01-c1` | `synthetic_rgb` | `fatigue` | 640×480, 480 fr @ 30fps | `CC0-synthetic` / `perm-synth-0001` | `g01-c1_f00024.png`, `f00143`, `f00292` (`g01-c1-drv`) |
| `g01-c1r` | `rgb` (LaPa) | `real;lapa;pose` | 588×588, 1 ảnh | `LaPa-non-commercial-teaching` / `lapa-licence-teaching` | `g01-c1r_lapa_3955689260_0.jpg`, tâm `(336, 348)` (`g01-c1r-drv`) |
| `g01-c2` | `simulated_gray` | `distraction` | 640×480, 480 fr @ 30fps | `CC0-synthetic` / `perm-synth-0001` | `g01-c2_f00057.png`, `f00179`, `f00274` (`g01-c2-drv`) |
| `g01-c2r` | `rgb` (LaPa) | `real;lapa;occlusion` | 518×510, 1 ảnh | `LaPa-non-commercial-teaching` / `lapa-licence-teaching` | `g01-c2r_lapa_9241149237_0.jpg`, tâm `(262, 302)` (`g01-c2r-drv`) |
| `g01-c3` | `synthetic_rgb` | `occlusion` | 640×480, 480 fr @ 30fps | `CC0-synthetic` / `perm-synth-0001` | `g01-c3_f00095.png`, `f00170`, `f00217` (`g01-c3-drv`) |
| `g01-c3r` | `rgb` (LaPa) | `real;lapa;expression` | 718×695, 1 ảnh | `LaPa-non-commercial-teaching` / `lapa-licence-teaching` | `g01-c3r_lapa_3499930831_0.jpg`, tâm `(343, 394)` (`g01-c3r-drv`) |

- **Quy tắc bản quyền & định danh:** Toàn bộ video track `face_state` dùng `role=driver`, `driver_id=drv-g01`; toàn bộ face box trên 12 ảnh landmark dùng `role=driver`, `face_uid=<clip_id>-drv`. Ảnh thật LaPa chỉ phục vụ giảng dạy phi thương mại, không đưa ảnh/video hay `.env` lên repo public hoặc dịch vụ ngoài.
- **Quy tắc QC A4 (`simulated_gray` vs NIR):** Clip `g01-c2` có `modality=simulated_gray` — đây là ảnh xám mô phỏng từ nguồn tổng hợp, tuyệt đối **không** ghi nhận hoặc đánh đồng với camera hồng ngoại NIR thật khi kiểm tra phiếu QC mục `A4`.

---

## 2. Ca khó & nguyên tắc xử lý theo Guideline `dms-lab-v1.1`

### 2.1 Video State & Event (`face_state`)
- **Mắt lệch (asymmetric):** Khi một mắt `closed` và mắt còn lại `open` hoặc `half`, quy tắc gộp bắt buộc đặt `eye=unknown`, `review_reason=asymmetric` và bật `can_review=true`. Thứ tự ưu tiên gộp: `occluded` → `unknown` → đồng nhất (`open`/`closed`) → `half` với `open/half` ra `half` → `closed` với `open/half` ra `unknown + asymmetric`.
- **Ngưỡng sự kiện ở 30 fps CFR:** Thời lượng tính inclusive ($n = \text{end} - \text{start} + 1$). Đặt giá trị `true` tại frame `start` và chuyển sang `false` tại frame `end+1`:
  - `eyes_closed_event`: `eye=closed` liên tục **≥ 16 frames** (> 0,5 s; 15 frames là chưa đạt ngưỡng).
  - `yawn_event`: `mouth=yawn` liên tục **≥ 30 frames** (≥ 1,0 s).
  - `phone_event`: `gaze=phone` liên tục **≥ 30 frames** (≥ 1,0 s; phân biệt với cúi đầu nhìn đùi là `other`).
  - Các đoạn ngắn hơn ngưỡng (ví dụ chớp mắt 4 frames) vẫn giữ state đúng thực tế, nhưng cờ event phải đặt `false`.
- **Đoạn chạm biên clip (frame `0` hoặc `479`):** Vẫn đặt event=`true` trong đoạn quan sát được; nếu ngắn hơn ngưỡng thì gắn `review_reason=partial_event` và `can_review=true`. Công cụ `normalize` tự ghi nhận trạng thái `pending` và không tính là positive hoặc lỗi ngưỡng.
- **Che khuất & ngoài khung hình:** Khi mắt/miệng bị che (khẩu trang, kính râm, tay che), đặt `occluded` hoặc `unknown` kèm `review_reason=occlusion` và `can_review=true`, không đoán bừa và không nối event qua đoạn `unknown`/`outside`. Khi tài xế ra khỏi khung hình, bật thuộc tính `outside` của track trên CVAT (không xóa frame) để bộ chuẩn hóa ghi `unknown` thay vì kéo nhãn qua.

### 2.2 Landmark 50 điểm & ảnh thật LaPa
- **Cấu trúc & group:** Mỗi ảnh gồm đúng 1 box `face` (`role=driver`, `face_uid=<clip_id>-drv`) và 7 skeleton cố định theo Bài 3 (`longmaytrai` 0–4, `longmayphai` 5–9, `songmui` 10–13, `mattrai` 14–21, `matphai` 22–29, `moingoai` 30–41, `moitrong` 42–49), gộp chung **một `group_id` khác 0**. Mắt nhắm hoặc môi khép cho phép điểm mi trên và mi dưới trùng nhau.
- **Visibility & `visibility_reason`:** Không xóa điểm và không đặt về `(0, 0)`. Đặt `occluded` (dung sai ±20 px) khi còn căn cứ ước lượng đường viền/đối xứng; đặt `outside` kèm `visibility_reason` (`mask`, `sunglasses`, `hand`, `out_of_image`, `blur`, `pose`, ...) khi mất hẳn căn cứ.
- **Ảnh thật LaPa (`g01-c1r`, `g01-c2r`, `g01-c3r`):** Chỉ gán khuôn mặt có tâm khớp tọa độ chỉ định trong `data/README_day21-g01.md`. Với các vùng khó (góc nghiêng `pose` ở `c1r`, che khuất `occlusion` ở `c2r`, biểu cảm mạnh `expression` ở `c3r`), giữ điểm ở `occluded` nếu còn cơ sở ước lượng và hạn chế đặt `outside` vì bài chấm ảnh thật đo sai số vị trí theo ngưỡng 8% khoảng cách giữa hai khóe mắt ngoài (điểm 14 và 26) — điểm `outside` hoặc thiếu đều tính sai vị trí.

---

## 3. Số liệu QC Before vs After, Overlap & Quyết định QC

Mẫu số đánh giá được tách **độc lập theo 3 tầng** (`A_state_frames`, `A_landmark_points`, `B_events`), không cộng dồn frame, điểm landmark và sự kiện.

### 3.1 Tổng hợp kiểm tra theo tầng (`before` vs `after`)

| Tầng đánh giá | Mẫu số (`sample_n`) | Lỗi xác nhận Before (`confirmed_errors` / tỷ lệ) | Lỗi xác nhận After (`confirmed_errors` / tỷ lệ) | Ghi chú xử lý |
|---|---|---|---|---|
| `A_state_frames` | `1.440` (3 clip × 480 frame visible) | `1.437 / 1.440` (`99,79%`, lỗi hệ thống `SCHEMA_ENUM`) | `0 / 1.440` (`0,00%`) | Sửa `review_reason='None'` → `'none'` trên track `face_state` và siết tight box theo 50 điểm |
| `A_landmark_points` | `600` (12 ảnh × 50 điểm) | `0 / 600` (`0,00%` lỗi schema; có hiệu chỉnh vị trí thủ công) | `0 / 600` (`0,00%`) | Chỉnh thủ công `c1` (Job 47), đặt `matphai` ảnh `g01-c1r` thành `outside` + `visibility_reason=pose`, siết tight box các job còn lại |
| `B_events` | `4` (3 confirmed + 1 pending) | `0 / 4` (`0,00%`) | `0 / 4` (`0,00%`) | 2 `eyes_closed` ở `g01-c1` (`18..33`, `278..293` = 16 fr), 1 `yawn` ở `g01-c3` (`282..311` = 30 fr), 1 `partial_end` pending ở `g01-c1` (`468..479` = 12 fr) |

### 3.2 Thống kê cờ tự động (`check`) & đối chiếu `review_log.csv`

| Nhóm / Mã Rule chính | Số cờ Before | Số cờ After | Phân loại xử lý trong `qc/review_log.csv` |
|---|---|---|---|
| Blockers (`BAD_FRAME_MAP`, `MISSING_DRIVER`, `NO_PERMISSION`, `EXPORT_COVERAGE`) | `0` | `0` | Đạt `0` blocker ở cả hai lượt |
| Schema (`SCHEMA_ENUM` — `review_reason='None'`) | `5` (`error`) | `0` | `5 fixed` — sửa triệt để giá trị chuỗi `'None'` → `'none'` trên `g01-c1`, `g01-c2`, `g01-c3` |
| Temporal (`EVENT_DURATION` — `partial_end`) | `1` (`review`) | `1` (`review`) | `1 false_positive` (nhãn đúng guideline) — đoạn `468..479` trên `g01-c1` (12 frames) chạm biên cuối clip, giữ `pending` |
| State (`EYE_AGGREGATE_MISMATCH`, `UNKNOWN_NO_REASON`, `REVIEW_FLAG`) | `0` | `0` | Đã kiểm nhất quán `eye = aggregate(eye_left, eye_right)` và `can_review` |
| Landmark (`BAD_GROUP`, `OUTSIDE_REASON`, `VISIBILITY_MIN`, `OUT_OF_FRAME_VISIBLE`) | `0` | `0` | Đủ 7 cụm / 50 IDs / `group_id != 0` và gán `visibility_reason=pose` cho `matphai` ảnh `g01-c1r` |

Quy trình review được thành viên `C` thực hiện trực tiếp từ `reports/before/report.html` và ghi đủ 6/6 flag vào `qc/review_log.csv` (`5` dòng `fixed`, `1` dòng `false_positive`, đầy đủ `status`, `reviewer=C`, `decision`, `evidence_ref` chỉ rõ `clip_id`, frame và lý do) trước khi xuất lại bản `after`.

### 3.3 Đo đồng thuận Overlap (`c1` vs `c1-r2`) & Phân xử bất đồng

Thành viên `B` gán độc lập bản `g01-c1-r2` (clip `g01-c1` và 3 ảnh tổng hợp = 150 điểm landmark, không kèm ảnh thật `g01-c1r`). Chạy `python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json` thu được:
- **State frame agreement (`g01-c1`, 480 frames):** `frame_error_rate = 0.0` (`0/480` frame lệch); đồng thuận từng trường `eye_left`, `eye_right`, `eye` (`479` frame + `1` `unknown` trùng khớp), `mouth`, `head`, `gaze`, `yawn_event`, `eyes_closed_event`, `phone_event` đều đạt `agreement = 1.0`, `macro_f1 = 1.0`, `cohen_kappa = 1.0` (các trường hằng số có `cohen_kappa = null`).
- **Event matching (`g01-c1`, tIoU ≥ 0,5, dung sai biên ≤ 3 frames):** `TP = 2`, `FP = 0`, `FN = 0`, `Precision = 1.0`, `Recall = 1.0`, `F1 = 1.0`, `boundary_violations = 0` (`start_err = 0`, `end_err = 0`, `tIoU = 1.0` cho cả hai sự kiện `eyes_closed` `18..33` và `278..293`; sự kiện `partial_end` `468..479` ở trạng thái `pending` được loại trừ đúng quy tắc ở cả `ref` và `pred`).
- **Landmark agreement (3 ảnh tổng hợp `f00024`, `f00143`, `f00292`, 150 điểm):** `NME = 0.00975` (`0.0097489589`), `within_tolerance = 125/150`, số điểm lệch vượt ngưỡng (`±5 px` visible) = `25/150` (`point_error_rate = 16,67%`: 5 điểm ở `f00024`, 10 điểm ở `f00143`, 10 điểm ở `f00292`, tập trung chủ yếu ở cụm lông mày `longmaytrai`/`longmayphai` và mắt trái khi đối chiếu giữa bản `c1` hiệu chỉnh tay trên Job 47 và bản `c1-r2`).
- **Phân xử bất đồng:** Thành viên `C` đối chiếu trực tiếp 25 điểm lệch giữa bản `A` (`c1`, Job 47 đã siết tay theo đường nét khuôn mặt) và `B` (`c1-r2`, Job 53) theo guideline `dms-lab-v1.1`, chấp nhận bản `c1` đã hiệu chỉnh làm tham chiếu chuẩn trong `work/after` và ghi nhận `reference_ok: true` trong `qc/qc_input_after.yaml`.

### 3.4 Kết luận QC (`qc/qc_summary.json` & `qc/qc_form.csv`)

- **Quyết định lượt Before:** **`Rework (batch)`** — phát hiện lỗi hệ thống ở tầng `A_state_frames` (`1.437 / 1.440 = 99,79% > 10%` do 5 khoảng `SCHEMA_ENUM` với `review_reason='None'`).
- **Quyết định lượt After:** **`Release`** — tất cả các tầng sau sửa đều đạt **`0,00% ≤ 5%`** (`A_state_frames`: `0/1.440`, `A_landmark_points`: `0/600`, `B_events`: `0/4`), `0` blocker, `0` lỗi `error`, `permission_ok=true`, `reference_ok=true`, `guideline_ok=true`, `coverage_ok=true`, `review_complete=true`, và đã hoàn tất 54 dòng kiểm tra (`A1–A8`, `B1–B7`) trong `qc/qc_form.csv`. Lưu ý phạm vi kết luận: quyết định chỉ áp dụng trên mẫu đã kiểm tra, không thay thế kiểm định sản phẩm hay Euro NCAP.

---

## 4. Phân tích hạn chế

1. **Khoảng cách miền dữ liệu (Domain gap):** Bộ video `g01-c1..c3` là dữ liệu tổng hợp (`synthetic_rgb` và `simulated_gray`) với đường nét nhân vật rõ ràng, thiếu nhiễu cảm biến, phản xạ kính/ánh sáng chói và đặc tính bức xạ của camera NIR trong cabin xe thật (`simulated_gray` không tương đương NIR). Ngược lại, 3 ảnh thật LaPa phản ánh tốt độ khó về góc nghiêng, che khuất và biểu cảm đời thực nhưng lại thiếu ngữ cảnh buồng lái và chuỗi chuyển động theo thời gian.
2. **Nhạy cảm biên thời gian ở 30 fps:** Với CFR 30 fps, ranh giới `eyes_closed` giữa 15 frames (0,500 s — `false`) và 16 frames (0,533 s — `true`) chỉ cách nhau đúng 1 frame (~33,3 ms). Sai lệch 1 frame khi người gán đặt keyframe chuyển giữa `half` và `closed` có thể đảo trạng thái toàn bộ sự kiện. Ngoài ra, nếu mở rộng sang video thực tế có tốc độ khung hình biến thiên (VFR), việc đếm theo số frame sẽ sai lệch so với thời lượng PTS nếu không chuẩn hóa frame-map trước.
3. **Giới hạn chuẩn chấm ảnh thật LaPa & che khuất nặng:** Tập LaPa gốc không có nhãn visibility (`visible`/`occluded`/`outside`) cho từng điểm nên không đánh giá tự động được quyết định che khuất; hơn nữa tiêu chí chấm vị trí (sai số ≤ 8% khoảng cách điểm 14–26) tính điểm `outside` là sai vị trí, tạo đánh đổi khó cho người gán ở các ca quay nghiêng sâu (`g01-c1r`) hoặc bị che nặng (`g01-c2r`).
4. **Giới hạn của kiểm tra tự động (`base_checks`):** Bộ rule tĩnh chỉ kiểm tra tính hợp lệ schema, nhất quán nội tại (ví dụ khớp giữa `eye_left`/`eye_right`/`eye` hoặc giữa state và event) và ngưỡng thời lượng, **không** đánh giá được độ chính xác ngữ nghĩa so với ground truth (`accuracy: not_evaluated` trong `summary.json`). Do đó, kết quả sạch cờ vẫn cần vòng phân xử chéo giữa các annotator (`c1` vs `c1-r2`) và phiếu QC thủ công để đảm bảo chất lượng thực chất.
