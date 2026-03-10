# Nền tảng Xử Lý Tài Liệu Offline

Hệ thống nội bộ theo hướng production để xử lý tài liệu trong mạng LAN, chạy hoàn toàn offline:

- phát hiện và xác minh chữ ký
- nhận dạng chữ viết tay tiếng Việt
- luồng kiểm duyệt thủ công có audit log
- API tích hợp nội bộ
- pipeline AI local cho train/eval/export model

## Công nghệ

- Backend: FastAPI + SQLAlchemy + Alembic + Celery
- AI/CV: OpenCV + PyTorch + abstraction ONNX Runtime
- Routing OCR/HTR: PaddleOCR baseline + TrOCR + fallback mock local
- Xác minh chữ ký: embedding verifier abstraction (lộ trình Siamese)
- CSDL: PostgreSQL (SQLite cho smoke test local)
- Queue: Redis
- Frontend: React + Vite
- Triển khai: Docker Compose

## Cấu trúc thư mục

```text
backend/
frontend/
ai/
  datasets/
  annotation/
  preprocessing/
  layout/
  signature/
  handwriting/
  training/
  evaluation/
  export/
  experiments/
docs/
scripts/
storage/
models/
  staging/
  production/
deployment/
```

## Khởi chạy nhanh

1. Tạo file môi trường:

```bash
cp .env.example .env
```

2. Khởi động dịch vụ:

```bash
docker compose up --build -d
```

3. Chạy migration:

```bash
cd backend
python -m alembic upgrade head
```

4. Seed dữ liệu demo:

```bash
python scripts/seed_demo.py
```

5. Truy cập:

- Frontend: `http://localhost:5173`
- Swagger API: `http://localhost:8000/docs`

## Demo import ZIP và matching

Trang demo web: `http://localhost:5173/demo-library`

Luồng demo 1 (import trước, dò sau):

1. Tạo file ZIP mẫu:

```bash
python scripts/generate_demo_library_zip.py
```

2. Vào trang `Demo import & matching`, import file:

- `storage/demo/generated/demo_library_samples.zip`

3. Upload ảnh truy vấn để dò:

- hệ thống trả tên file khớp nhất
- trả phần trăm độ giống
- trả phần trăm nghi ngờ

Luồng demo 2 (one-shot đúng nghiệp vụ):

- chọn **1 ảnh truy vấn** + **1 file ZIP database**
- bấm **So khớp trực tiếp từ ZIP**
- hệ thống trả file match + tỷ lệ nghi ngờ ngay, không cần import trước

## Script chính

- Runtime:
  - `scripts/dev_up.ps1|sh`
  - `scripts/seed_demo.ps1|sh`
  - `scripts/run_demo.ps1|sh`
  - `scripts/test_all.ps1|sh`
- MLOps:
  - `scripts/train_region_detector.ps1|sh`
  - `scripts/eval_region_detector.ps1|sh`
  - `scripts/train_htr.ps1|sh`
  - `scripts/eval_htr.ps1|sh`
  - `scripts/train_signature_verifier.ps1|sh`
  - `scripts/eval_signature_verifier.ps1|sh`
  - `scripts/verify_signature_pair.py`
  - `scripts/fetch_hf_dataset_files.py`
  - `scripts/fetch_mendeley_dataset_files.py`
  - `scripts/convert_svc2004_to_offline.py`
  - `scripts/prepare_detailsemnet_multisource.py`
  - `scripts/export_onnx.ps1|sh`
  - `scripts/build_feedback_dataset.py`
- Demo matching:
  - `scripts/generate_demo_library_zip.py`
  - `scripts/generate_demo_library_zip.ps1|sh`

## Snapshot kiểm tra

- `python -m pytest backend/tests -q`
- `cmd /c npm --prefix frontend run build`
- `python scripts/generate_demo_library_zip.py`
- `python scripts/train_region_detector.py`
- `python scripts/eval_region_detector.py`
- `python scripts/train_htr.py`
- `python scripts/eval_htr.py`
- `python scripts/train_signature_verifier.py`
- `python scripts/eval_signature_verifier.py`
- `python scripts/export_onnx.py`
- `python scripts/seed_demo.py`
- `python scripts/build_feedback_dataset.py`

## Tài liệu

- `docs/architecture.md`
- `docs/database.md`
- `docs/api.md`
- `docs/deployment.md`
- `docs/review-workflow.md`
- `docs/model-integration.md`
- `docs/ml-dataset.md`
- `docs/ml-training.md`
- `docs/ml-evaluation.md`
- `docs/model-registry.md`
- `docs/error-analysis.md`
- `docs/handover.md`
- `docs/progress.md`
- `docs/decisions.md`
- `docs/detailsemnet-multisource.md`
- `ai/datasets/detailsemnet_source_catalog.json`
