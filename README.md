# Research & Engineering Notes

Concise technical notes covering applied AI research, computer vision evaluation, production ML engineering, and security/systems patterns grounded in shipped repositories and thesis work.

## Index

| Date | Category | Title | Source Repo |
| :--- | :--- | :--- | :--- |
| 2026-12-30 | `COMPUTER VISION` | [Fixing Threshold & Aggregation Leakage in Small-Sample CNNs](notes/2026-12-leakage-free-cnn-evaluation.md) | [fabric-defect-cnn-dual-branch-cnn](https://github.com/MahdiHbb1/fabric-defect-cnn-dual-branch-cnn) |
| 2026-12-30 | `PRODUCTION ML` | [Eliminating Train/Inference Encoding Skew in FraudLens](notes/2026-12-fraudlens-train-inference-skew.md) | [fraud-app-project](https://github.com/MahdiHbb1/fraud-app-project) |
| 2026-12-30 | `AI SYSTEMS` | [Deterministic Rules First, LLM Explanations Second in Alert Triage](notes/2026-12-deterministic-ai-anomaly-triage.md) | [signalrewind](https://github.com/MahdiHbb1/signalrewind) |

## Auto-Sync Schema (`notes/index.json`)

The GitHub profile repository (`MahdiHbb1/MahdiHbb1`) reads `notes/index.json` daily via GitHub Actions and renders the three newest entries on the profile README.

Each entry uses the following fields:

- `slug`: unique identifier
- `date`: ISO date (`YYYY-MM-DD`)
- `category`: short domain label (e.g., `COMPUTER VISION`, `PRODUCTION ML`, `AI SYSTEMS`)
- `title`: concise article title
- `summary`: one-sentence takeaway
- `path`: relative path to the Markdown note inside this repo
- `source_repo`: repository slug (`MahdiHbb1/<repo>`) referenced by the note
