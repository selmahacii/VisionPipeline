# VisionPipeline

Finds and follows objects in a video, then turns them into figures.

<img src=".github/assets/poster.svg" width="100%" alt="VisionPipeline. Finds and follows objects in a video, then turns them into figures. A video or a camera is read frame by frame. YOLOv8 finds the objects, DeepSORT follows them. Results are stored in three levels: raw, clean, figures.">

## How it works

1. A video or a camera is read frame by frame.
2. YOLOv8 finds the objects, DeepSORT follows them.
3. Results are stored in three levels: raw, clean, figures.

## What is inside

- Live view over WebSocket
- Follow-up of the model over time and a retraining job
- Prometheus and Grafana for monitoring

## Good to know

Without the YOLO and DeepSORT packages, the program switches to simulated detections. Check the log to know which one is running.

## Run it

```bash
docker compose up -d

# or the API alone
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Python, FastAPI, YOLOv8, DeepSORT, MLflow, Airflow, Vue.

---

Made by [Selma Haci](https://github.com/selmahacii).
