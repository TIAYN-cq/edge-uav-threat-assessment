# 🛸 UAV Threat Assessment Platform

> **Notice:** This is the main code repository for the paper **"Lightweight Edge Multimodal LLM Framework for Low-Altitude UAV Threat Assessment"**. The full source code will be released after the paper is accepted.

A graphical platform for multi-target UAV detection, tracking, and intelligent threat assessment built on a **two-layer rule-and-reasoning decision framework**. The first layer uses a deterministic hard-rule engine to rapidly identify clear high-risk threats, while the second layer leverages an Ollama multimodal large language model (VLM/LLM) to perform deep reasoning on complex and ambiguous scenarios, outputting threat levels, countermeasure recommendations, and structured scene descriptions. The system integrates **TG-FVTC / FA-TG-FVTC visual token compression** to enable efficient local multimodal inference under consumer-grade GPU constraints (e.g., 8 GB VRAM).

## ✨ Key Features

- **All-in-One Graphical Interface (Gradio Web UI):** Covers the complete closed-loop workflow across four tabs: **📹 Detection & Tracking**, **🗺 Scene Analysis**, **🎯 Threat Assessment**, and **📊 Results Playback**.
- **3-Layer Anti-ID-Switch Multi-Object Tracking:** Combines Global Motion Compensation (GMC), delayed confirmation (`PendingTarget`), multi-frame AKAZE keypoint matching, and ResNet18 ReID appearance features.
- **Joint Rule + Multimodal LLM Safety Decision-Making (Tiers 0–5):**
  - **Layer 1 (Deterministic Rule Engine):** Airspace pre-gating `R0` (outputs "None" when zero targets are present) plus 5 hard rules (`R1` No-Fly Zone intrusion, `R2` high-speed approach to sensitive zones, `R3` anomalous maneuvering, `R4` loitering in sensitive zones, `R5` reconnaissance trajectory) with millisecond-level response.
  - **Layer 2 (Single KV-Shared Narrative-Attribution Decoding):** A single local Ollama MLLM call first produces a visual–trajectory narrative description and then generates a structured threat verdict.
  - **Code-Level Joint Safety Arbitration:** Enforces bilateral asymmetric bounds (in-track floor `L_low = Low` + rule-based ceiling `L_max`), a joint threat-level–countermeasure partial-order constraint `(L_i*, a_i*) ⪯ (L_max, a_{r*})`, and a confidence-gated / fault-tolerant fallback chain (Tiers 0–5, covering low confidence, JSON parsing failures, and timeout/offline degradation, with fully auditable `decision_tier` and `decision_source`).
- **TG-FVTC & FA-TG-FVTC Visual Token Compression:** Supports four precision presets (Fast / Balanced / Accurate / Raw Image) and Overview+ROI single-image fusion (`Montage`), substantially reducing visual token consumption for multimodal inference.
- **Intelligent Scene Recognition & Interactive Zone Calibration:** Supports automatic LLM recognition of background facilities (`L1`–`L4` risk grading) with one-click restricted-zone generation, as well as manual zone management by clicking points directly on the scene image or entering coordinates.
- **Modular Plugin-Friendly Architecture:** YOLO weight files (`.pt`), test dataset videos, and custom prompts (`.txt`) can be added or replaced on demand.

## 🚀 Quick Start

### 1. Install Dependencies

Requires **Python 3.10+**. Run the following command in the project root directory:

```bash
pip install -r requirements.txt
```

### 2. Prepare Custom Resources (Optional / On Demand)

This repository is a clean platform release and does not include dataset videos, YOLO weights, or custom prompt files. Add them as follows:

1. **YOLO Detection Model (`.pt`):**
   - Place a trained UAV detection YOLO model at `modules/best.pt` (or anywhere in the project, then select or enter the `.pt` path in the **📹 Detection & Tracking** tab after launching).
2. **Multimodal LLM (Ollama, Optional):**
   - Install and start [Ollama](https://ollama.com/) (default address `http://localhost:11434`), then pull any multimodal vision model, for example:
     ```bash
     ollama pull gemma3:4b
     # or qwen2.5vl:3b / qwen2.5vl:7b / minicpm-v4.6:1b, etc.
     ```
   - If Ollama is not installed or running, the system still supports detection and tracking, manual restricted-zone calibration, and Layer 1 rule-engine threat assessment.
3. **Custom Prompts (`prompts/*.txt`, Optional):**
   - Standard default prompt templates are built in and work out of the box.
   - To customize prompts, refer to `prompts/README.md` and place the corresponding `.txt` files in `prompts/` for automatic hot-reloading at runtime.
4. **Test Videos:**
   - Upload `.mp4` videos directly in the **📹 Detection & Tracking** tab after launching the UI.

### 3. Launch the System

- **Windows One-Click Launch:** Double-click `run.bat`
- **Command Line Launch:**
  ```bash
  python app.py
  ```

After launching, open `http://127.0.0.1:7860` in your browser.

## 📂 Project Directory Structure

```text
├── app.py                      # Main Gradio Web UI entry point
├── config.py                   # Global configuration (paths, thresholds, LLM model list, compression settings, countermeasure library)
├── run.bat                     # Windows one-click launch script (auto-detects venv / Conda / system Python)
├── requirements.txt            # Python dependency list
├── README.md                   # Project documentation
├── modules/                    # Core functional modules
│   ├── __init__.py
│   ├── tracker.py              # Multi-object tracker (YOLO + ResNet18 ReID + AKAZE + GMC, with lazy model loading)
│   ├── data_parser.py          # Trajectory data (track.txt) parser
│   ├── zone_manager.py         # Airspace restricted-zone manager (Shapely polygon spatial calculations)
│   ├── feature_extractor.py    # UAV motion and spatial behavior feature extraction
│   ├── rule_engine.py          # Layer 1 decision-making: 5 hard-rule engine (R1–R5)
│   ├── llm_reasoner.py         # Layer 2 decision-making: Ollama multimodal reasoner
│   ├── threat_evaluator.py     # Two-layer decision orchestrator (bilateral bounds + joint partial-order RoE constraint + Tiers 0–5 fallback chain)
│   ├── token_compressor.py     # TG-FVTC & FA-TG-FVTC visual token compression and Montage fusion
│   └── visualizer.py           # High-resolution image annotation and statistical chart rendering
├── prompts/                    # Custom prompt templates directory
├── data/                       # User videos and persistent restricted-zone directory
└── output/                     # Evaluation output directory
```

## 🖥️ Graphical Interface Workflow

1. **📹 Detection & Tracking:** Select or confirm the YOLO `.pt` weight path → upload a UAV video → adjust the confidence threshold → click **▶ Start Detection & Tracking** to view detection previews and `track.txt` trajectory outputs.
2. **🗺 Scene Analysis:**
   - **Intelligent Recognition:** Select recognition precision (Fast / Balanced / Accurate / Raw Image) and an Ollama vision model → click **🔍 Analyze Scene** → adjust each object's risk level (`L1`–`L4`) in the table below → click **✅ Generate Zones** to convert them into restricted zones and overlay them on the image.
   - **Manual Management:** Expand **🛠 Manually Manage Restricted Zones** at the bottom to pick polygon vertices by clicking directly on the scene image or enter coordinates to add/delete zones.
3. **🎯 Threat Assessment:** Check **Enable LLM Reasoning** → click **🔍 Run Threat Assessment** to inspect the threat-level distribution chart, detailed reasoning process, target trajectory plots, and structured natural-language scene description (videos with no UAVs automatically output a video-level "None" risk result).
4. **📊 Results Playback:** Drag the sampled-frame slider to inspect video keyframes overlaid with restricted zones and color-coded target threat levels (red = High, orange = Medium, green = Low).
