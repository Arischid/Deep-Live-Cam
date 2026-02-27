# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Deep Live Cam is a Python-based AI face-swapping desktop application. It supports GUI mode (CustomTkinter), CLI/headless mode, and live webcam mode. The core pipeline uses InsightFace for face detection/swapping and GFPGAN for face enhancement.

### Environment

- **Python 3.10** is required (pinned dependency versions are not compatible with 3.12+). A virtualenv at `/workspace/venv` is set up with `python3.10`.
- **ffmpeg** must be on `$PATH` (checked at startup via `pre_check()` in `modules/core.py`).
- AI model files must exist in `/workspace/models/`:
  - `inswapper_128_fp16.onnx` (face swapping)
  - `GFPGANv1.4.pth` (face enhancement)
  - `buffalo_l` models are auto-downloaded by InsightFace on first run to `~/.insightface/models/`.

### Running the app

- **Activate venv**: `source /workspace/venv/bin/activate`
- **GUI mode**: `python run.py --execution-provider cpu` (requires a display; use `Xvfb :99 -screen 0 1280x720x24 &` and `DISPLAY=:99` for headless environments)
- **CLI/headless mode**: `python run.py -s <source_image> -t <target_image> -o <output_path> --execution-provider cpu`
- **Help**: `python run.py --help`

### Type checking

- `mypy --config-file mypi.ini modules/` (note: config file is named `mypi.ini`, not `mypy.ini`)
- There are 4 pre-existing type errors in the codebase; these are not regressions.

### Key gotchas

- The `modules/ui.py` import of `customtkinter` happens at module load time. Even CLI mode imports `modules.ui`, but it only calls `ui.init()` if not in headless mode.
- `onnxruntime-gpu` is installed by default on non-Darwin platforms. Without a GPU, the app falls back to `CPUExecutionProvider` automatically.
- The `face_swapper.py` `pre_check()` attempts to download model files from HuggingFace if missing. The URL in code points to a blob URL which may not work for direct downloads; pre-download models manually.
- No automated test suite exists in this repository. Testing is done via manual execution of `python run.py`.
