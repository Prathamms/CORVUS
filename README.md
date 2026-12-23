# CORVUS

CORVUS is a Python traffic video analysis project for vehicle tracking, accident risk detection, zone monitoring, event logging, replay clips, and optional Telegram or Discord alerts.

## Requirements

- Python 3.10 or newer
- Windows, Linux, or macOS for video processing; the live display uses OpenCV GUI support
- A video file you have permission to analyze
- Optional NVIDIA GPU for accelerated inference

## Setup

From this directory:

```bash
python -m venv .venv
```

Activate it, then install dependencies:

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
```

Ultralytics downloads the required YOLO weights on first run. The first startup therefore needs internet access. For best results, use a machine with a supported GPU; CPU inference can be slow.

## Run

Put a sample video in `videos/` (this repository does not include one), then run:

```bash
python main.py --video videos/test_video.mp4
```

Useful options:

```text
--box-only       Use bounding boxes instead of segmentation
--no-deepsort    Disable DeepSORT tracking
--edge           Apply edge-device settings
--start-frame N  Start at frame N
```

Run `python main.py --help` for the full list. Run commands from the `Code` directory so the default configuration and relative output paths resolve correctly.

## Optional alert configuration

Create a local `.env` file in `Code/` with values you control:

```dotenv
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
DISCORD_WEBHOOK_URL=
```

Alerts stay disabled when credentials are empty. Never commit `.env` or real credentials. Do not share videos containing people or private locations without appropriate permission.

## Configuration and output

- `config.py` contains detector, tracker, zone, and output settings.
- `zones.json` defines the configured monitoring zones.
- Runtime logs, event records, screenshots, and replay clips are written to generated output folders and ignored by Git.
- `videos/` is intentionally excluded from Git to avoid accidentally publishing large or sensitive footage.

## Notes

TensorRT and OpenVINO export paths require their platform-specific runtimes and compatible hardware. They are optional and are not needed for the standard run.
