# Deep Live Cam

## Cursor Cloud specific instructions

### Overview

Deep Live Cam is a Python desktop application for real-time AI face-swapping in images, videos, and webcam feeds. It uses InsightFace for face detection/swapping and GFPGAN for face enhancement. It has both a GUI mode (CustomTkinter) and a headless CLI mode.

### Python Version

The project requires **Python 3.10** (installed via `deadsnakes` PPA). Always use the venv at `/workspace/venv` which is based on Python 3.10. Activate with `source /workspace/venv/bin/activate`.

### Required Model Files

Two model files must exist in `/workspace/models/`:
- `inswapper_128_fp16.onnx` — from `https://huggingface.co/hacksider/deep-live-cam/resolve/main/inswapper_128_fp16.onnx`
- `GFPGANv1.4.pth` — from `https://huggingface.co/hacksider/deep-live-cam/resolve/main/GFPGANv1.4.pth`

On first run, InsightFace also auto-downloads `buffalo_l` models to `~/.insightface/models/`.

### Running the Application

- **GUI mode**: `python run.py` (requires `$DISPLAY` to be set; available in Cloud VM)
- **Headless/CLI mode**: `python run.py -s <source_face.jpg> -t <target.jpg> -o <output.jpg> --execution-provider cpu`
- The Cloud VM has no GPU, so always use `--execution-provider cpu`.

### Linting

- `mypy --config-file mypi.ini modules/ run.py` — note the config file is named `mypi.ini` (not `mypy.ini`). Pre-existing type errors exist in the codebase.

### Key Gotchas

- The `requirements.txt` uses `--extra-index-url https://download.pytorch.org/whl/cu118` for PyTorch CUDA builds. On the Cloud VM (no GPU), the CUDA-flavored `torch` and `onnxruntime-gpu` still install and work in CPU-fallback mode.
- `tensorflow` has a minor `typing-extensions` version conflict warning; this is benign and does not affect runtime.
- There are no automated tests in this repository.
- The NSFW content filter model (`opennsfw2`) is downloaded automatically on first face-swap run.
