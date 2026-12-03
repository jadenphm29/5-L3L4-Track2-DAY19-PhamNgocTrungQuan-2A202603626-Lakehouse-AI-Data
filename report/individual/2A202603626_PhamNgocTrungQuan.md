# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Phạm Ngọc Trung Quân
- **MSSV:** 2A202603626
- **Lớp:** K5 · L3/L4 · Track 2 · Day 19
- **Repo bài nộp:** `5-L3L4-Track2-DAY19-PhamNgocTrungQuan-2A202603626-Lakehouse-AI-Data`
- **Commit gốc trước khi chỉnh sửa:** `928a42e` (commit nộp cuối cùng sẽ được cập nhật khi push lên remote)
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - Hệ điều hành: `Linux 7.2.15-4-omarchy x86_64`
  - Python (`.venv`): `Python 3.11.18`
  - Dependency (`lab/config/requirements.txt`): `numpy==2.0.2`, `pytest==8.4.2`

## 2. Tóm tắt cách làm

Toàn bộ phần cài đặt của học viên được thực hiện trong [`lab/src/template.py`](../../lab/src/template.py) (giữ nguyên chữ ký các hàm được cấp và bổ sung hai helper nội bộ `_resolve_warehouse_dir`, `_load_chunks` để dùng chung thao tác tạo thư mục warehouse và nạp JSON kèm `compute_chunk_hash`):

- **M1 (`build_run_manifest`, `run_time_travel_proof`):** Tạo đối tượng manifest ghim `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. Nạp `logix_corpus_v1.json` để tạo `snap_v1`, ghi `run_manifest.json`, cập nhật `logix_corpus_v2_update.json` qua `replace_rows_by_key(..., key_field="chunk_id")` tạo `snap_v2`. Đọc ngược `run_manifest.json` từ đĩa và gọi `table.read_rows(snapshot_id=...)` để truy lại dữ liệu v1 trong khi `table.current_snapshot_id` vẫn giữ ở `snap_v2`.
- **M2 (`run_direct_vs_catalog_drill`):** Nạp 8 chunk v1 qua `LocalIcebergCatalog`, dùng `DirectPathTableReader(table.metadata_path)` để đọc trực tiếp 8 dòng và bắt ngoại lệ `PermissionError` khi gọi `write_rows(...)`; sau đó mở bảng qua `catalog.load_table(...)`, gọi `append_rows(...)` thêm 1 chunk thứ 9 và kiểm tra `snap_after > snap_before`.
- **M3 (`run_delete_but_still_there_drill`):** Nạp `logix_corpus_v1.json`, rồi nạp riêng `logix_recalled_chunk.json` (`CHUNK-RECALL-01`) trong một commit riêng để tách file vật lý `recall_file`. Thực hiện tuần tự: `logical_delete(["CHUNK-RECALL-01"])` (ẩn ở latest nhưng còn ở `snap_before_delete` và trên đĩa), `expire_snapshots(keep_last=1)` (không đọc được `snap_before_delete` qua catalog — ném `KeyError`, nhưng `recall_file` vẫn còn trên đĩa), và `remove_orphan_files()` (xóa hẳn file mồ côi khỏi đĩa).
- **M4 (`reembed_incremental`, `run_hash_keyed_reembed_drill`):** Tạo tập khóa `seen_keys` dạng `(chunk_hash, model_id, dimension)` từ `existing_embeddings` và sao chép toàn bộ bản ghi cũ sang `output = list(existing_embeddings)`. Khi duyệt `chunks`, chỉ gọi `embedder.embed(...)` nếu khóa chưa tồn tại trong `seen_keys`, giúp bỏ qua 6 chunk không đổi ở lần cập nhật v2 và giữ song song vector `64d` lẫn `128d` khi cutover.
- **M5 (`run_partition_pruning_drill`):** Tạo bảng `logix.policy_chunks_partitioned` với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`, nhóm 8 chunk của v1 theo `depot_id` (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`) và gọi `append_rows` theo từng nhóm để sinh 4 data file riêng biệt, sau đó chạy `table.explain_pruning(region_prefix="HN", depot_id="HN-CG")`.
- **Stretch S1 (`run_v2_to_v3_upgrade_drill`):** Tạo bảng `logix.policy_v2_to_v3` ở `format_version=2`, nạp 8 chunk v1 (`snap_v2`), nâng cấp bằng `table.upgrade_to_v3()`, gọi `logical_delete(["CHUNK-SLA-04B"])` tạo `snap_v3` kèm file sidecar `puffin/dv-*.json`, rồi đọc lại cả `snap_v2` (8 dòng) và `snap_v3` (7 dòng có `_row_id`).

**Giới hạn mô phỏng:** Engine `LocalIcebergCatalog` / `LocalIcebergTable` mô phỏng cơ chế Iceberg trên filesystem cục bộ bằng JSON (metadata, manifest-list, manifest) và JSONL (dữ liệu), sử dụng khóa writer theo OS và `os.replace` thay cho REST Catalog phân tán; file `puffin/dv-*.json` chỉ là JSON sidecar mô phỏng deletion vector chứ không phải định dạng nhị phân Puffin chuẩn; `bucket_transform` dùng MD5 thay cho Murmur3; và `DeterministicMrlEmbedder` tạo vector L2-normalized xác định từ hash của token chứ không tải model Qwen3 hay đo chất lượng truy hồi ngữ nghĩa.

## 3. Kết quả và bằng chứng

- Mã nguồn bài làm: [`lab/src/template.py`](../../lab/src/template.py)
- Manifest do M1 tạo: [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)
- Log tự kiểm tra:
  - Core (M1–M5): [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt)
  - Edge cases & FROZEN: [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt)
  - Stretch (S1): [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)

Lệnh kiểm tra đã chạy từ thư mục gốc repo:

```bash
.venv/bin/python lab/tools/check_frozen.py
.venv/bin/python lab/src/template.py
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
.venv/bin/python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m stretch
```

Kết quả tổng hợp thực tế:
- `check_frozen.py`: `FROZEN OK: 17/17 protected files match.`
- `pytest-core.txt`: `8 passed, 2 deselected in 0.14s`
- `pytest-edge.txt`: `20 passed in 0.28s`
- `pytest-stretch.txt`: `2 passed, 8 deselected in 0.06s`

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` (và nằm trong [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Bằng chứng manifest:** [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json) ghi `"run_id": "run-20261202-1610-001"`, `"table": "logix.policy_chunks"`, `"snapshot_id": 1001`, `"model_id": "Qwen3-Embedding-0.6B-LocalZeroKey"`, `"dimension": 64`, `"prompt_version": "ops-assistant-v2.3"`, `"index_version": "cosine-mrl64-v1"`.
- **Hành vi quan sát được:**
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - Tại `snap_v1`, `CHUNK-COD-01A` trả về `"Chinh sach thu ho COD LogiX-VN v1: Phi dich vu COD ap dung la 1.5% gia tri don hang tai 12 buu cuc Ha Noi."` và có đủ 8 `historical_chunk_hashes`.
  - Tại latest (`snap_v2`), `CHUNK-COD-01A` trả về `"Chinh sach thu ho COD LogiX-VN v2: Phi dich vu COD cap nhat thanh 2.0% gia tri don hang ap dung tu thang 12/2026."`.
  - Thao tác time travel đọc lại đúng snapshot cũ từ manifest mà không làm rollback `current_snapshot_id`.

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` (trong [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Hành vi quan sát được:**
  - `DirectPathTableReader` đọc được `direct_read_count = 8` dòng từ file `metadata.json`.
  - Khi gọi `direct_reader.write_rows(...)`, engine ném `PermissionError` → `direct_write_blocked = True`.
  - Khi ghi thêm 1 chunk qua `LocalIcebergCatalog`, `catalog_count_after_write = 9` và `catalog_snapshot_advanced = True`.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` (trong [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Hành vi quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False`, nhưng `present_in_prior_snapshot = True` và `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: đọc `snap_before_delete` ném `KeyError` (`prior_snapshot_readable_after_expire = False`), nhưng `physical_file_exists_after_expire_before_orphan = True` vì dữ liệu vật lý chưa được dọn.
  - Sau `remove_orphan_files()`: `physical_file_exists_after_orphan_cleanup = False`, danh sách `removed_orphan_files` chứa 1 file `data/part-*.jsonl` của chunk thu hồi.

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` (trong [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Hành vi quan sát được:**
  - Lần đầu với `v1_chunks` (64d): `initial_embed_calls = 8`.
  - Lần cập nhật với `v2_chunks` (64d): `incremental_embed_calls = 2` (chỉ nhúng lại `CHUNK-COD-01A` và `CHUNK-COD-01B` bị đổi nội dung; 6 chunk còn lại tái sử dụng theo khóa `(chunk_hash, model_id, 64)`).
  - Lần cutover sang `dimension = 128`: `cutover_dim128_calls = 8`.
  - Tổng số bản ghi trả về: `total_embedding_rows = 18` (`8 + 2 + 8`) và `has_both_dim64_and_dim128 = True`, cho thấy vector cũ 64d và mới 128d tồn tại song song.

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` (trong [`pytest-core.txt`](../../lab/results/pytest-core.txt))
- **Hành vi quan sát được:**
  - Khi ghi 8 chunk theo 4 nhóm `depot_id`, plan có `total_files = 4`.
  - Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`: `files_pruned = 3`, `files_scanned = 1` (bỏ qua 3 trong 4 file dựa trên metadata `region_prefixes` và `depot_buckets`).
  - Kết quả trả về đúng `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` (log tại [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt))
- **Hành vi quan sát được:**
  - `format_version_after_upgrade = 3`.
  - Đọc snapshot v2 trước khi xóa trả về `v2_snapshot_count = 8` dòng; đọc snapshot v3 sau `logical_delete(["CHUNK-SLA-04B"])` trả về `v3_snapshot_count = 7` dòng.
  - Mỗi dòng ở `snap_v3` đều có trường `_row_id` (`row_ids_present = True`) và thư mục `puffin/` sinh ra file sidecar `dv-*.json` (`puffin_dv_created = True`).
  - Cả 2 test stretch đều đạt (`2 passed, 8 deselected in 0.06s`).

## 4. Quyết định kỹ thuật

**Quyết định giữ lại toàn bộ bản ghi cũ trong `reembed_incremental` kết hợp khóa tổ hợp `(chunk_hash, model_id, dimension)`:**

- **Đầu vào / Đầu ra:** Nhận danh sách `chunks`, `existing_embeddings`, `embedder`, `model_id`, `dimension`; trả về danh sách hợp nhất chứa cả các hàng embedding cũ lẫn các hàng mới được tính cho những khóa `(chunk_hash, model_id, dimension)` chưa xuất hiện.
- **Đánh đổi:** Cách này làm tăng dung lượng bảng vector trong giai đoạn chuyển tiếp (18 hàng thay vì 8 hàng sau cutover từ `64d` sang `128d`), nhưng đổi lại cho phép triển khai cutover không gián đoạn (index cũ `64d` vẫn phục vụ truy vấn trong khi index `128d` đang được dựng, và có thể rollback ngay nếu cần), đồng thời tiết kiệm chi phí tính toán khi corpus cập nhật từng phần (chỉ 2/8 lần gọi embedder ở v2).
- **Phân biệt production vs. mô phỏng:** Trong hệ thống thật (Apache Iceberg v2/v3 với Spark/DuckDB/Flink và REST Catalog), bảng dữ liệu lưu dạng Parquet cùng Puffin binary deletion vectors/statistics, partition `bucket` dùng Murmur3-32 và compaction chạy nền; còn trong bài thực hành, `lakehouse_engine.py` mô phỏng các khái niệm bất biến, snapshot, manifest pruning và sidecar xóa bằng JSON/JSONL thuần Python để chạy zero-key trên máy cá nhân.

## 5. Khó khăn và cách xử lý

1. **Thiếu dependency trong Python hệ thống:** Khi kiểm tra ban đầu bằng Python hệ thống, lệnh import `numpy` báo `ModuleNotFoundError: No module named 'numpy'`. Cách xử lý: tạo môi trường ảo `.venv` (`Python 3.11.18`, đã được khai báo trong `.gitignore`) và cài đúng `lab/config/requirements.txt` (`numpy==2.0.2`, `pytest==8.4.2`), không thay đổi `requirements.txt` hay file khóa.
2. **Tổ chức dữ liệu cho M5 Partition Pruning:** Nếu nạp toàn bộ 8 chunk v1 trong một lần `append_rows`, tất cả sẽ nằm trong 1 data file nên không thể prune file theo bưu cục/vùng. Cách xử lý: nhóm dữ liệu theo `depot_id` (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`) và gọi `append_rows` cho từng nhóm để tạo 4 data file riêng biệt, giúp tầng manifest ghi nhận thống kê phân vùng riêng cho mỗi file (`files_pruned = 3`, `files_scanned = 1`).

## 6. Tự đánh giá và sử dụng AI

### Tự đánh giá theo [`docs/RUBRIC.md`](../../docs/RUBRIC.md)

| Checkpoint / Tiêu chí | Điểm tối đa | Kết quả tự kiểm | Trạng thái |
|---|---:|---|---|
| CP1 / M1 — Time Travel và Run Manifest | 25 | 2/2 test M1 đạt; có `run_manifest.json` | Đạt yêu cầu test cục bộ |
| CP2 / M2 — Direct Path và Catalog | 10 | 1/1 test M2 đạt | Đạt yêu cầu test cục bộ |
| CP3 / M3 — Delete-But-Still-There | 25 | 2/2 test M3 đạt | Đạt yêu cầu test cục bộ |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | 2/2 test M4 đạt | Đạt yêu cầu test cục bộ |
| CP5 / M5 — Partition Pruning | 15 | 1/1 test M5 đạt | Đạt yêu cầu test cục bộ |
| **Tổng điểm chính** | **100** | **8/8 core + 20/20 edge/frozen đạt** | Đạt điều kiện core |
| S1 — Stretch v2→v3 (tùy chọn) | +5 | 2/2 test stretch đạt | Đạt yêu cầu test cục bộ |

*(Lưu ý: Điểm chính thức do coach/TA xác nhận sau khi kiểm tra code, bằng chứng và vấn đáp theo `docs/RUBRIC.md`.)*

### Sử dụng AI và tự kiểm chứng

- **Công cụ AI sử dụng:** Trợ lý lập trình AI (Antigravity / Gemini) hỗ trợ hoàn thiện các hàm TODO 1–7 trong `lab/src/template.py`, tổng hợp lệnh chạy kiểm thử và rà soát cấu trúc báo cáo.
- **Tự kiểm chứng:** Đã tự chạy đầy đủ `check_frozen.py` (`17/17` file khớp), `template.py` smoke run, toàn bộ suite `autograder` (core + stretch), `test_edge_cases.py`, `test_frozen.py` và `test_content_scope.py`, đồng thời đối chiếu trực tiếp các trường trả về thực tế của từng hàm với log lưu trong `lab/results/`.

## 7. Tài liệu tham khảo

- Tài liệu hướng dẫn và quy định trong repo: [`README.md`](../../README.md), [`docs/student_guide.md`](../../docs/student_guide.md), [`docs/CHECKPOINTS.md`](../../docs/CHECKPOINTS.md), [`docs/RUBRIC.md`](../../docs/RUBRIC.md), [`docs/RULES.md`](../../docs/RULES.md), [`docs/SUBMISSION.md`](../../docs/SUBMISSION.md), [`docs/references/README.md`](../../docs/references/README.md), [`docs/references/duckdb/iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
- Đặc tả tham chiếu được dẫn trong tài liệu bài: Apache Iceberg Specification (https://iceberg.apache.org/spec/) và Apache Iceberg Puffin Specification (https://iceberg.apache.org/puffin-spec/).
