<div align="center">

# 🧠 SmartCrowd Vision API
### Real-Time Computer Vision & Crowd Analytics Engine powered by FastAPI & YOLOv8

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00599C?style=for-the-badge&logo=opencv&logoColor=white)](https://github.com/ultralytics/ultralytics)
[![OpenCV](https://img.shields.io/badge/OpenCV-Headless-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![DeepFace](https://img.shields.io/badge/DeepFace-Facial_Emotion_AI-FF6F00?style=for-the-badge)](https://github.com/serengil/deepface)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center">
  The AI inference microservice powering the <a href="https://github.com/Rida1019-taki/Smart-Crowd">SmartCrowd Platform</a>. Delivers real-time person counting, spatial density calculations, RTSP live stream analysis, and facial emotion sentiment detection using YOLOv8 and DeepFace.
</p>

[Key Features](#-key-features) • [Inference Architecture](#-inference-architecture) • [API Reference](#-api-reference) • [Getting Started](#-getting-started) • [Author](#-author)

</div>

---

## 📌 Overview

Large venues require continuous visual telemetry to predict crowd stampedes, prevent bottleneck surges at security gates, and monitor fan sentiment during high-tension events.

**SmartCrowd Vision API** is a high-throughput Python backend built with **FastAPI** and **Ultralytics YOLOv8**. Designed for concurrent video ingestion, it processes CCTV footage, RTSP camera streams, and drone images frame-by-frame, outputting instant metrics on head counts, inter-person distances, and crowd mood profiles.

---

## ✨ Key Features

- 🎯 **YOLOv8 Object Detection:** High-speed person detection and localized bounding box extraction using `yolov8n.pt`.
- 📐 **Crowd Density & Spatial Gap Metrics:** Calculates people per square meter and computes average physical spacing between individuals (`avgGapCm`).
- 🎭 **Crowd Sentiment via DeepFace:** Facial recognition pipeline classifying dominant crowd emotions (Happy, Neutral, Stressed, Aggressive).
- 🎥 **RTSP Camera & Async Video Processing:** Background worker queues (`/analyze-video`) for long CCTV video clips with polling endpoints (`/video-status/{id}`).
- 🌐 **CORS & Multi-Zone Management:** Preconfigured zone capacities (`/zones`) integrating with the Next.js frontend portal.

---

## 🏗️ Inference Architecture

```mermaid
flowchart TD
    Sources["CCTV Camera (RTSP) / Video Upload / Image Snapshot"]

    subgraph FastAPI ["FastAPI Service Layer"]
        Router["REST Ingestion Endpoints"]
        BgTasks["Async Background Worker Queue"]
    end

    subgraph VisionPipeline ["Computer Vision Inference Pipeline"]
        CV2["OpenCV Frame Processor"]
        YOLO["YOLOv8 (Person Detection)"]
        DeepFace["DeepFace (Emotion Classifier)"]
        SpatialCalc["Spatial Gap & Density Estimator"]
    end

    subgraph Telemetry ["Telemetry & Metrics Output"]
        Metrics["Person Count + Density (ppl/m²) + Emotions + Saturation Alerts"]
    end

    Sources --> Router
    Router -->|Long Video| BgTasks
    Router -->|Live Frame| CV2
    BgTasks --> CV2
    CV2 --> YOLO & DeepFace
    YOLO --> SpatialCalc
    SpatialCalc --> Metrics
    DeepFace --> Metrics
```

---

## 📡 API Reference

Base URL: `http://localhost:8000`  
Interactive Swagger Docs: `http://localhost:8000/docs`

| Method | Endpoint | Description | Payload / Params |
|:---|:---|:---|:---|
| `POST` | `/analyze-upload` | Analyze uploaded image file | `multipart/form-data (zoneId, file)` |
| `POST` | `/analyze-image` | Analyze image from remote URL | `JSON { zoneId, imageUrl }` |
| `POST` | `/analyze-video` | Submit video for async frame-by-frame inference | `multipart/form-data (zoneId, file)` |
| `GET` | `/video-status/{job_id}` | Poll progress and retrieve completed video metrics | Path Param: `job_id` |
| `GET` | `/analyze-camera` | Live inference snapshot from RTSP feed | Query Params: `?zoneId=&cameraUrl=` |
| `GET` | `/zones` | Retrieve stadium zone capacity configurations | None |
| `GET` | `/status` | Service health, hardware acceleration, and model state | None |

### Sample Response (`/analyze-upload`):
```json
{
  "zoneId": "gate_north",
  "personCount": 142,
  "density": 2.84,
  "capacity": 200,
  "full": false,
  "avgGapCm": 48.5,
  "dominantEmotion": "neutral",
  "emotions": {
    "happy": 32.1,
    "neutral": 58.4,
    "stressed": 9.5
  },
  "timestamp": "2026-11-28T19:50:00Z"
}
```

---

## 🚀 Getting Started

### Prerequisites
* **Python 3.10** or higher
* **pip** and **virtualenv**

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rida1019-taki/Smart-Crowd-Backend.git
   cd Smart-Crowd-Backend
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On Linux/macOS:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the FastAPI Server:**
   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

Visit [http://localhost:8000/docs](http://localhost:8000/docs) to explore and execute interactive OpenAPI requests.

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
