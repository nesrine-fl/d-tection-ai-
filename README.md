# Habit Ndir – Interview Stress Insight Toolkit

Habit Ndir is a research prototype that helps investigators, psychologists, and social workers monitor micro-expressions that correlate with discomfort during interviews. The tool ingests a video feed, extracts quantitative indicators such as blink rate, jaw stiffness, and posture shifts, and translates them into easy-to-read comfort, alert, and stress graphs.

## Components

1. **Detectors** – Computer-vision powered extractors (eye-blink, jaw-tension, motion jitter).
2. **Feature Fusion** – Normalizes detector scores and builds a unified stress vector.
3. **Inference Engine** – Applies heuristics or lightweight ML models to estimate comfort, alert, and stress scores.
4. **UI Layer** – CLI demo included; can be extended to Streamlit/desktop dashboards.  

## Quick start (minimal runner)

Install the core dependencies (OpenCV + NumPy):

```bash
pip install -r requirements.txt
```

Run the lightweight CLI that only prints scores to the console:

```bash
# webcam 0 for ~10 seconds @30fps
PYTHONPATH=src python -m habit_ndir.ui.simple_cli --video 0 --frames 300
```

Pass a video file path to replay a recorded interview:

```bash
PYTHONPATH=src python -m habit_ndir.ui.simple_cli --video recordings/session.mp4
```

## Advanced (optional) UI & reporting

If you want Rich tables, Typer commands, CSV/PNG exports, and pandas/matplotlib analytics:

1. Install extras:
   ```bash
   pip install typer rich pandas matplotlib
   ```
2. Run the original CLI:
   ```bash
   PYTHONPATH=src python -m habit_ndir.ui.cli run --video sample.mp4 --export ./reports
   ```

> ℹ️ For real facial-landmark tracking, add MediaPipe on a supported Python (e.g., `pip install mediapipe==0.10.14` when using Python 3.11) and connect the detectors to those landmarks.

> ⚠️ **Ethics & Privacy**  
> Always obtain informed consent before recording or analyzing interview footage. The tool is a decision-support aid; final judgement must remain with certified specialists.

