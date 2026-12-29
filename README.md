# Edge AI · Computer Vision · Embedded ML

**Making detectors fast enough for a drone, and working out when the big model is worth its energy.**

M.Sc. Automotive Software Engineering · M.Sc. Embedded Systems, TU Chemnitz (2026) · Based in Germany

[![IEEE paper](https://img.shields.io/badge/IEEE_ISCSET_2026-paper-00629B)](https://doi.org/10.1109/ISCSET70652.2026.11722958)
[![Thesis](https://img.shields.io/badge/Master's_thesis-grade_1.0-2E7D32)](https://doi.org/10.60687/2026-0192)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?logo=nvidia&logoColor=white)
![Jetson Nano](https://img.shields.io/badge/Jetson_Nano-76B900?logo=nvidia&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?logo=onnx&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)

## Highlights

- **Published research:** dynamic model switching for real-time UAV inspection, run on a Jetson Nano with
  TensorRT FP16. There the large YOLO model takes 8.8x the small one's runtime; on an RTX 5090 only 1.3x,
  and switching stops paying off.
- **31% less projected energy** than my thesis's hand-tuned switching policy at the same F1, by switching on
  the small model's current-frame confidence (Anti-UAV benchmark).
- **Counter-drone tracking:** +0.068 state accuracy from tracker changes alone, at zero extra detector energy
  (158 sequences, CI +0.056 to +0.080). A follow-up check showed per-frame detection does just as well, and
  the write-up says so.
- **LLM application on top of the detectors:** RAG over maintenance manuals (pgvector + BM25 in SQL), a
  tool-calling agent, vision-LLM review and an MCP server, deployed on Azure. Fully source-supported answers
  went from 4/12 to 11/12 on held-out questions.
- **Every study after the thesis is pre-registered:** success criteria committed to Git before any result,
  negative results published.

## Projects

| Project | What it is | Key result |
|---|---|---|
| [Dynamic Model Switching](https://github.com/tejachirravuri/Dynamic_Model_Switching_For_RealTime_UAV_Inspection) | Master's thesis code: per-frame switching between a fast and an accurate YOLO detector on UAV inspection video | Gains largest on the hardest footage; best policy depends on the domain, not the model family |
| [Inspection Copilot](https://github.com/tejachirravuri/insulator-inspection-copilot) | YOLO + vision LLM + RAG agent + MCP server, FastAPI, Docker, CI, Azure | Keyword retrieval MRR@10 0.33 → 0.60 with BM25; 41 tests |
| [Adaptive Switching](https://github.com/tejachirravuri/adaptive-switching) | Calibrated and online escalation thresholds (conformal risk control, energy-budget controller) | Energy budget held within ±10% in 97.5% of Anti-UAV streams; 31% energy saving vs the thesis policy |
| [Counter-Drone Switching](https://github.com/tejachirravuri/counter-drone-switching) | Track-aware escalation and tracker tuning on Anti-UAV (29,489 frames) | Tracker fixes +0.068 state accuracy; the large model on every frame adds only +0.004 |

*Energy figures after the thesis are projections from detector energies measured on a Jetson Nano. On-device
measurement of the full pipeline is next.*
