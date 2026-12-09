# Airport Queue Intelligence System

AI-powered airport passenger queue monitoring, congestion analysis, and forecasting.

## Problem
Airport operators need timely and actionable information about queues at security, check-in, immigration, and boarding locations. Camera feeds alone do not provide reliable queue counts, wait-time trends, or early warnings.

## Proposed solution
A privacy-conscious operational analytics platform that:
1. Ingests licensed recorded videos or authorized live camera streams.
2. Detects people using YOLO and temporarily tracks them with ByteTrack.
3. Measures configured queue-zone occupancy, entries, exits, and dwell time.
4. Estimates waiting time using observed processing rates and calibrated baselines.
5. Forecasts queue counts and congestion using historical data.
6. Presents alerts and decision-support recommendations to airport staff.

**Important:** People in view are not automatically queue members. Queue occupancy is measured inside explicitly configured regions, and waiting-time and forecasting outputs require validation before being used operationally. No facial recognition is required.

## Technology
- AI engine: Python, OpenCV, Ultralytics YOLO, ByteTrack, Scikit-learn / XGBoost
- Backend: FastAPI, PostgreSQL, SQLAlchemy, Alembic
- Frontend: React, TypeScript, Tailwind CSS
- Optional infrastructure as scale grows: Redis, Docker, S3-compatible object storage

## Repository layout (planned)
```text
ai-engine/      Detection, tracking, zone analytics, prediction
backend/        FastAPI application and tests
frontend/       React user interface
database/       Schema documentation and migrations
datasets/       Sample metadata and dataset instructions (do not commit large videos)
docs/           Architecture, API contracts, evaluation
scripts/        Local setup and maintenance scripts
.github/        Collaboration and CI
```

## Milestone 1: video -> queue metrics
- [ ] Run a short, appropriately licensed MP4 through YOLO person detection.
- [ ] Add ByteTrack with transient track IDs.
- [ ] Configure one polygon queue zone.
- [ ] Count persons inside the queue zone using a consistent bounding-box anchor.
- [ ] Export annotated MP4 and timestamped CSV metrics.
- [ ] Record CPU performance and basic count accuracy on manually reviewed frames.

**Definition of done:** a teammate can follow the setup guide and process an example video without modifying code; reported zone counts are checked against manually annotated sample frames.

## Working agreement
- `main` is the stable branch.
- Create short-lived `feature/<task-name>` branches.
- Open a pull request with a summary, testing evidence, and screenshots/video samples where helpful.
- Never commit credentials, CCTV recordings, large datasets, model weights, or generated outputs.
- Discuss API and metric schemas before independently implementing connected modules.

## Local startup (Windows PowerShell; after cloning)
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics opencv-python numpy pandas
```

A runnable detector and pinned dependency files will be added in Milestone 1. The commands above prepare an initial CPU-compatible environment.

## License and privacy
Use only authorized or appropriately licensed airport footage. Avoid storing individual identities or biometric information. Retain only the operational data necessary for evaluation and product functionality.
