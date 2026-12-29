### Edge AI for drone vision: when is the big model worth running?

I finished two master's degrees at TU Chemnitz in 2026, in Automotive Software Engineering and in
Embedded Systems. My thesis was on dynamic model switching for real-time UAV inspection: a drone runs a
small, fast detector on every frame and calls a larger, slower one only when it seems worth it. Since then
I have kept pulling on that one question, mostly to find out where the idea stops paying off.

Everything below is public. From Stage B on, each study was pre-registered: method and success criteria
committed to Git before any result existed. Several came out negative, and the write-ups say so.

| | Repository | Question | What I found |
|---|---|---|---|
| Thesis | [Dynamic_Model_Switching_For_RealTime_UAV_Inspection](https://github.com/tejachirravuri/Dynamic_Model_Switching_For_RealTime_UAV_Inspection) | Can per-frame switching between YOLO models help on inspection footage? | Yes, most on the harder domains. The payoff depends on the hardware: the large model takes 8.8x as long as the nano one on a Jetson Nano but only 1.3x on an RTX 5090, where switching saves no runtime once its own overhead is counted. Published at IEEE ISCSET 2026 ([paper](https://doi.org/10.1109/ISCSET70652.2026.11722958), [thesis](https://doi.org/10.60687/2026-0192)). |
| A | [insulator-inspection-copilot](https://github.com/tejachirravuri/insulator-inspection-copilot) | What does an application around these detectors look like? | YOLO detection with fast-to-accurate switching, a vision-LLM second opinion that flags unclear cases for a human, and a tool-calling agent over maintenance manuals (hybrid retrieval with BM25 in SQL, MCP server). Was deployed on Azure. A prompt change, adopted under a rule fixed in advance, raised fully source-supported answers from 4/12 to 11/12 on held-out questions. |
| B | [adaptive-switching](https://github.com/tejachirravuri/adaptive-switching) | Can the switching threshold be set from calibration data with a statistical guarantee? | The guarantee holds but is useless at this data size: it needs about 300 independent videos for a 1% risk target, and each calibration split had 22. A simpler signal (the small model's confidence on the current frame) did beat the thesis policy on Anti-UAV: 31% less projected energy at the same F1, though with no guarantee attached. |
| B2 | same repo | Can an online controller keep risk or energy on target? | The energy-budget controller kept usage within 10% of its budget in 97.5% of Anti-UAV streams. The risk controller worked on the insulator videos (target met in 80% of runs vs 57%) but not on Anti-UAV, where errors are too rare to learn from. |
| C | [counter-drone-switching](https://github.com/tejachirravuri/counter-drone-switching) | For counter-drone tracking, is tracker state a better switching signal than confidence? | No (+0.0006 state accuracy, CI includes 0). Running the large model on every frame added only +0.004. Most track failures happened on frames where the small model had found the drone. |
| D | same repo | So fix the tracker instead? | Tracker changes alone, on the same detections, raised state accuracy from 0.714 to 0.782 at no extra detector energy. But outputting the small model's top box on every frame, with no tracker at all, also scores 0.782. The original tracker was throwing detections away. |

Splitting by video rather than by frame mattered more than I expected; neighbouring frames are almost the
same image, and a frame-level split makes everything look better. The lesson that cost me the most was in
Stage D. I compared the new tracker against the old one and never against having no tracker at all.
When I finally ran that comparison, after the results were in, it changed what the result meant.

All energy numbers after the thesis are projections from detector energies I measured on a Jetson Nano
(TensorRT FP16), not measurements of the running policies. Measuring the full pipeline on the device is
the next step.

**Tools I used here:** Python, PyTorch / Ultralytics YOLO, ONNX Runtime, TensorRT on Jetson Nano, NumPy,
pandas, scikit-learn, FastAPI, PostgreSQL with pgvector, Claude API, Docker, GitHub Actions, Azure.
