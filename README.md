# Lab 5 - Dockerized Multi-Model AIoT Inference Service

Project này triển khai một dịch vụ AI inference cho bài Lab 5, dùng FastAPI để cung cấp API xử lý dữ liệu cảm biến và ảnh, sau đó đóng gói bằng Docker/Docker Compose để chạy như một service độc lập.

## Mục tiêu

- Xây dựng AIoT inference service có nhiều loại đầu vào.
- Xử lý dữ liệu cảm biến dạng JSON cho các tác vụ anomaly detection, forecast và risk prediction.
- Xử lý ảnh upload bằng model ONNX nhẹ.
- Cung cấp Swagger UI để kiểm thử API.
- Cung cấp giao diện web đơn giản để upload và phân loại ảnh.
- Đóng gói ứng dụng bằng Docker và chạy bằng Docker Compose.

## Công nghệ sử dụng

- Python
- FastAPI
- Uvicorn
- ONNX Runtime
- Pillow
- Docker
- Docker Compose

## Cấu trúc thư mục

```text
app/                 Mã nguồn FastAPI service
docs/                Tài liệu hướng dẫn và ghi chú bài lab
models/              Thư mục chứa model khi tải về
optional_examples/   Ví dụ chuyển đổi model PyTorch/TensorFlow
outputs/             Log kết quả inference
sample_images/       Ảnh mẫu để test API ảnh
sample_requests/     Request mẫu cho API cảm biến
scripts/             Script tải model và smoke test
tests/               Test API local
Dockerfile           File build Docker image
docker-compose.yml   Cấu hình chạy service bằng Docker Compose
requirements.txt     Danh sách thư viện Python
RUN_GUIDE.md         Hướng dẫn chạy nhanh
RUN_TEST_LOG.txt     Log chạy thử
```

## Các endpoint chính

```text
GET  /health
GET  /model-info
POST /detect-anomaly
POST /forecast
POST /predict-risk
GET  /vision/model-info
POST /classify-image
POST /classify-image-annotated
GET  /classify-image-demo
```

Sau khi chạy service, có thể mở:

```text
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/health
http://127.0.0.1:8000/classify-image-demo
```

## Tải model ảnh

Project dùng model SqueezeNet ONNX pretrained ImageNet-1K để demo phân loại ảnh. Model không được nhúng sẵn để giảm dung lượng project.

Chạy lệnh:

```bash
python scripts/download_vision_model.py
```

Sau khi tải, cần có các file:

```text
models/vision/squeezenet1.1-7.onnx
models/vision/imagenet_classes.txt
```

## Chạy local

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python scripts/download_vision_model.py
uvicorn app.main:app --reload
```

### Linux/macOS

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python scripts/download_vision_model.py
uvicorn app.main:app --reload
```

## Chạy bằng Docker

Build image:

```bash
docker build -t lab5-aiot-inference:v4 .
```

Chạy container:

```bash
docker run --rm --name lab5-aiot-api -p 8000:8000 \
  -v $(pwd)/outputs:/app/outputs \
  -v $(pwd)/models/vision:/app/models/vision \
  lab5-aiot-inference:v4
```

Windows PowerShell:

```powershell
docker run --rm --name lab5-aiot-api -p 8000:8000 `
  -v ${PWD}/outputs:/app/outputs `
  -v ${PWD}/models/vision:/app/models/vision `
  lab5-aiot-inference:v4
```

## Chạy bằng Docker Compose

```bash
docker compose up --build
```

Dừng service:

```bash
docker compose down
```

## Smoke test

```bash
python scripts/smoke_test_local.py
```

Kết quả mong đợi:

```text
LOCAL_PIPELINE_TEST_PASS
```

## Tài liệu tham khảo trong project

```text
docs/HUONG_DAN_CHAY_VA_QUAN_SAT.md
docs/DUONG_DI_MODEL_TRONG_THUC_TE.md
docs/docker_environment_comparison.md
docs/docker_desktop_gui_beginner.md
docs/docker_ubuntu_engine_beginner.md
docs/submission_checklist_v4.md
docs/model_formats_for_students.md
```

## Sản phẩm cần nộp

- Ảnh kiểm tra `/health` khi chạy local.
- Ảnh giao diện `/classify-image-demo` sau khi upload ảnh.
- Ảnh Swagger UI tại `/docs`.
- Ảnh Docker Desktop Images.
- Ảnh Docker Desktop Containers đang chạy.
- Ảnh Docker Desktop Logs.
- File log trong thư mục `outputs/`.
- Bảng so sánh chạy local và chạy bằng Docker.
