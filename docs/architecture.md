# Architecture (draft)

Recorded video / authorized camera -> OpenCV ingestion -> YOLO detection -> ByteTrack -> configured zone analysis -> aggregated metrics -> FastAPI -> PostgreSQL -> React dashboard.

Future: XGBoost forecasting, alerts, Redis/WebSockets and object storage. Keep detection, metrics and UI modules independently testable.

Metric contracts must define timestamp timezone, observation window, camera ID, zone ID, person count, observed entries/exits, and data quality. Do not infer a waiting-time ground truth from queue counts alone.
