# 🛸 UAV Threat Assessment Platform

> **Notice:** This is the main code repository for the paper **"Lightweight Edge Multimodal LLM Framework for Low-Altitude UAV Threat Assessment"**. The full source code will be released after the paper is accepted.

A graphical platform for multi-target UAV detection, tracking, and intelligent threat assessment built on a **two-layer rule-and-reasoning decision framework**. The first layer uses a deterministic hard-rule engine to rapidly identify clear high-risk threats, while the second layer leverages a local multimodal large language model (VLM/LLM — powered by **Ollama** by default, with full support for **`llama.cpp`** GGUF / `llama-server` deployment and integration) to perform deep reasoning on complex and ambiguous scenarios, outputting threat levels, countermeasure recommendations, and structured scene descriptions. The system integrates **TG-FVTC / FA-TG-FVTC visual token compression** to enable efficient local multimodal inference under consumer-grade GPU constraints (e.g., 8 GB VRAM).

---

## ✨ Key Features

- **All-in-One Graphical Interface (Gradio Web UI):** Covers the complete closed-loop workflow across four tabs: **📹 Detection & Tracking**, **🗺 Scene Analysis**, **🎯 Threat Assessment**, and **📊 Results Playback**.
- **3-Layer Anti-ID-Switch Multi-Object Tracking:** Combines Global Motion Compensation (GMC), delayed confirmation (`PendingTarget`), multi-frame AKAZE keypoint matching, and ResNet18 ReID appearance features.
- **Joint Rule + Multimodal LLM Safety Decision-Making (Tiers 0–5):**
  - **Layer 1 (Deterministic Rule Engine):** Airspace pre-gating `R0` (outputs "None" when zero targets are present) plus 5 hard rules (`R1` No-Fly Zone intrusion, `R2` high-speed approach to sensitive zones, `R3` anomalous maneuvering, `R4` loitering in sensitive zones, `R5` reconnaissance trajectory) with millisecond-level response.
  - **Layer 2 (Single KV-Shared Narrative-Attribution Decoding):** A single local multimodal LLM call first produces a visual–trajectory narrative description and then generates a structured threat verdict.
  - **Code-Level Joint Safety Arbitration:** Enforces bilateral asymmetric bounds (in-track floor `L_low = Low` + rule-based ceiling `L_max`), a joint threat-level–countermeasure partial-order constraint `(L_i*, a_i*) ⪯ (L_max, a_{r*})`, and a confidence-gated / fault-tolerant fallback chain (Tiers 0–5, covering low confidence, JSON parsing failures, and timeout/offline degradation, with fully auditable `decision_tier` and `decision_source`).
- **TG-FVTC & FA-TG-FVTC Visual Token Compression:** Supports four precision presets (Fast / Balanced / Accurate / Raw Image) and Overview+ROI single-image fusion (`Montage`), substantially reducing visual token consumption for multimodal inference.
- **Intelligent Scene Recognition & Interactive Zone Calibration:** Supports automatic LLM recognition of background facilities (`L1`–`L4` risk grading) with one-click restricted-zone generation, as well as manual zone management by clicking points directly on the scene image or entering coordinates.
- **Modular Plugin-Friendly Architecture:** YOLO weight files (`.pt`), test dataset videos, and custom prompts (`.txt`) can be added or replaced on demand.

---

## 🚀 Quick Start

### 1. Clone Repository & Install Dependencies

Requires **Python 3.10+**. Clone the repository and install dependencies in the project root directory:

```bash
git clone https://github.com/TIAYN-cq/edge-uav-threat-assessment.git
cd edge-uav-threat-assessment
pip install -r requirements.txt
```

> **Tip (NVIDIA GPU Users):** To accelerate YOLO detection and ResNet18 ReID feature extraction on GPU, install a CUDA-enabled build of PyTorch matching your local CUDA toolkit first (see [PyTorch Get Started](https://pytorch.org/get-started/locally/)), then run `pip install -r requirements.txt`.

### 2. Prepare Custom Resources (Optional / On Demand)

This repository is a clean platform release and does not include dataset videos, YOLO weights, or custom prompt files. Add them as follows:

1. **YOLO Detection Model (`.pt`):**
   - Place a trained UAV detection YOLO model at `modules/best.pt` (or anywhere in the project, then select or enter the `.pt` path in the **📹 Detection & Tracking** tab after launching).
2. **Multimodal LLM (Optional, Ollama / `llama.cpp`):**
   - For complete environment setup, model downloads, 8 GB VRAM tuning, and project integration steps, see **[🧠 Local Multimodal LLM Deployment & Project Integration Guide](#-local-multimodal-llm-deployment--project-integration-guide)** below (**Option 1: Ollama** is recommended out of the box; **Option 2: `llama.cpp`** covers standalone GGUF / `llama-server` deployment).
   - If no local LLM service is installed or running, the system still supports detection and tracking, manual restricted-zone calibration, and Layer 1 rule-engine threat assessment (automatically falling back via Tiers 4–5).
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

After launching, open `http://127.0.0.1:7860` in your browser (you can customize the port via the `GRADIO_PORT` environment variable, e.g., `GRADIO_PORT=7861 python app.py`).

---

## 🧠 Local Multimodal LLM Deployment & Project Integration Guide

Layer 2 visual-semantic reasoning supports two local deployment options, both capable of running smoothly on consumer-grade 8 GB VRAM GPUs when paired with the built-in TG-FVTC / FA-TG-FVTC token compression:

---

### Option 1: Ollama Environment Setup & Model Deployment (Recommended Default, Out-of-the-Box)

The platform communicates with Ollama natively via the Python `ollama` SDK. Follow the 4 steps below to deploy and connect with zero code changes.

#### Step 1: Install Ollama

- **Windows:**
  - Download and run the official installer from [https://ollama.com/download](https://ollama.com/download);
  - Or install via PowerShell using `winget`:
    ```powershell
    winget install Ollama.Ollama
    ```
- **Linux:**
  ```bash
  curl -fsSL https://ollama.com/install.sh | sh
  ```
- **Verify Installation:**
  ```bash
  ollama --version
  ```

#### Step 2: Configure Ollama Environment Variables (Recommended, Including 8 GB VRAM Optimization)

Configure the following environment variables according to your hardware setup:

| Environment Variable | Recommended Value | Purpose |
| :--- | :--- | :--- |
| `OLLAMA_MODELS` | e.g., `D:\ollama_models` | Custom model storage directory (avoids filling up drive `C:` on Windows) |
| `OLLAMA_HOST` | `127.0.0.1:11434` or `0.0.0.0:11434` | Listen address; keep default for local use, or set `0.0.0.0:11434` for LAN/remote access |
| `OLLAMA_FLASH_ATTENTION` | `1` | Enables Flash Attention to reduce VRAM usage during multi-image context inference |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | Quantizes the KV cache to Q8, significantly lowering peak VRAM usage on 8 GB GPUs |
| `OLLAMA_KEEP_ALIVE` | `10m` (or `0`) | Controls how long the model stays loaded in VRAM (`10m` avoids cold reloads; `0` releases VRAM immediately) |

- **Windows (PowerShell — persist for current user; restart Ollama tray app or terminal afterward):**
  ```powershell
  [Environment]::SetEnvironmentVariable("OLLAMA_MODELS", "D:\ollama_models", "User")
  [Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0:11434", "User")
  [Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
  [Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
  [Environment]::SetEnvironmentVariable("OLLAMA_KEEP_ALIVE", "10m", "User")
  ```
- **Linux (`systemd` service override):**
  ```bash
  sudo systemctl edit ollama.service
  ```
  Add the following block:
  ```ini
  [Service]
  Environment="OLLAMA_MODELS=/data/ollama_models"
  Environment="OLLAMA_HOST=0.0.0.0:11434"
  Environment="OLLAMA_FLASH_ATTENTION=1"
  Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
  Environment="OLLAMA_KEEP_ALIVE=10m"
  ```
  Reload and restart the service:
  ```bash
  sudo systemctl daemon-reload && sudo systemctl restart ollama
  ```

#### Step 3: Start Service & Pull Multimodal Vision Models

1. **Start the Ollama Service:**
   - **Windows:** Launch Ollama from the Start menu (the tray icon confirms it is running), or run `ollama serve` in a terminal.
   - **Linux:** Run `sudo systemctl start ollama` (or `ollama serve` in the foreground).
2. **Pull a Multimodal Vision Model** (both example models below are pre-registered in `AVAILABLE_MODELS` inside `config.py` and run smoothly on 8 GB GPUs or edge devices):

   | Model Name | Pull Command | Approx. Size / VRAM | Notes & Recommended Use |
   | :--- | :--- | :--- | :--- |
   | `qwen3.5:4b` | `ollama pull qwen3.5:4b` | ~3.3 GB / 6–8 GB VRAM | Primary 4B multimodal model with balanced scene understanding and reasoning for 8 GB GPUs |
   | `minicpm-v4.6:1b` | `ollama pull minicpm-v4.6:1b` | ~1.5 GB / 4 GB VRAM | Ultra-lightweight 1B edge vision model for low-VRAM and fast inference |

   > Other multimodal models pre-configured in `config.py` (such as `gemma3:4b`, `qwen2.5vl:3b`, `qwen2.5vl:7b`, `qwen3-vl:2b`, `qwen3-vl:4b`, and `gemma4:e2b`) are also supported on demand.

   ```bash
   # Pull example models (choose one or both)
   ollama pull qwen3.5:4b
   ollama pull minicpm-v4.6:1b
   ```

3. **Verify Model Availability & GPU Acceleration:**
   ```bash
   # 1. List locally installed models
   ollama list

   # 2. Verify Ollama HTTP API connectivity
   curl http://localhost:11434/api/tags

   # 3. Smoke-test inference (run `ollama ps` in another terminal to verify PROCESSOR shows 100% GPU)
   ollama run qwen3.5:4b "Hello, briefly introduce yourself."
   # Or test MiniCPM-V 4.6 1B:
   # ollama run minicpm-v4.6:1b "Hello, briefly introduce yourself."
   ollama ps
   ```

#### Step 4: Connect Ollama to This Project

1. **Local Default Connection (Zero Configuration):**
   - `config.py` reads `OLLAMA_HOST = os.environ.get("OLLAMA_HOST", "http://localhost:11434")`. As long as Ollama is running locally on port `11434`, simply launch `python app.py` or `run.bat`.
2. **Remote Server / Custom Port Connection:**
   - **Method A (Recommended — Environment Variable, no code changes):**
     - Windows PowerShell:
       ```powershell
       $env:OLLAMA_HOST="http://<OLLAMA_SERVER_IP>:11434"
       python app.py
       ```
     - Windows CMD:
       ```cmd
       set OLLAMA_HOST=http://<OLLAMA_SERVER_IP>:11434
       python app.py
       ```
     - Linux / macOS:
       ```bash
       export OLLAMA_HOST="http://<OLLAMA_SERVER_IP>:11434"
       python app.py
       ```
   - **Method B (Edit `config.py`):**
     Update the `# Ollama / LLM 配置` section in `config.py`:
     ```python
     OLLAMA_HOST = os.environ.get("OLLAMA_HOST", "http://192.168.1.100:11434")
     AVAILABLE_MODELS = [
         "qwen3.5:4b",
         "minicpm-v4.6:1b",
         # Add any additional pulled or imported model names here
     ]
     DEFAULT_MODEL = "qwen3.5:4b"
     LLM_TIMEOUT = 120  # Increase to 180–300 on lower-spec hardware or cold starts
     ```
     > Note: `MODEL_PRIORITY = AVAILABLE_MODELS`. When the UI model dropdown is left blank, the system automatically picks the first available model in `AVAILABLE_MODELS` order.
3. **Verify in the Web UI:**
   - Open `http://127.0.0.1:7860` → go to **🗺 Scene Analysis** → click **🔄 Refresh Model List**;
   - Confirm your deployed model appears in the dropdown and status panel;
   - In **🎯 Threat Assessment**, check **Enable LLM Reasoning** to activate two-layer cooperative assessment.

---

### Option 2: `llama.cpp` Environment Setup, Multimodal Model Deployment & Integration

If you prefer running standalone GGUF multimodal models directly with **`llama.cpp`** (`llama-server`) without the Ollama runtime, or using your own quantized GGUF weights, follow the 4 steps below.

#### Step 1: Install or Build `llama.cpp`

- **Method A (Recommended — Official Prebuilt Binaries):**
  1. Download the prebuilt archive for your platform from [ggml-org/llama.cpp Releases](https://github.com/ggml-org/llama.cpp/releases):
     - **Windows + NVIDIA GPU:** Download `llama-*-bin-win-cuda-12.*-x64.zip` together with the matching `cudart-llama-bin-win-cuda-12.*-x64.zip` and extract both into the **same folder**.
     - **Windows CPU-only:** Download `llama-*-bin-win-cpu-x64.zip`.
     - **Linux:** Download the matching `ubuntu-x64` package or build from source.
  2. Add the extracted directory to your system `PATH` (or invoke `./llama-server` directly from that directory).
- **Method B (Build from Source with CMake):**
  ```bash
  git clone https://github.com/ggml-org/llama.cpp.git
  cd llama.cpp

  # NVIDIA GPU (CUDA) build
  cmake -B build -DGGML_CUDA=ON
  cmake --build build --config Release -j

  # CPU-only build (when no NVIDIA GPU is available)
  # cmake -B build && cmake --build build --config Release -j
  ```
  The compiled binary is placed at `build/bin/Release/llama-server.exe` (Windows) or `build/bin/llama-server` (Linux).

#### Step 2: Prepare Multimodal GGUF Weights & Vision Projector (`mmproj`)

> **Important:** Multimodal vision inference in `llama.cpp` requires **both the main language model `.gguf` and its matching vision projector `mmproj-*.gguf`**. Without `--mmproj`, `llama-server` runs in text-only mode and cannot process video keyframes or target crops sent by this platform.

- **Method A (Recommended — Auto-Pull via `llama-server -hf`):**
  Modern `llama.cpp` supports `-hf` to automatically download both the GGUF model and its paired `mmproj` file from Hugging Face (see Step 3).
- **Method B (Manual Download to Local Directory):**
  Use `huggingface-cli` to download **Qwen3.5 4B** or **MiniCPM-V 4.6 1B** together with its matching vision projector (`mmproj`):
  ```bash
  pip install -U huggingface_hub

  # Example 1: Download Qwen3.5 4B (Q4_K_M + mmproj)
  huggingface-cli download unsloth/Qwen3.5-4B-GGUF \
    Qwen3.5-4B-Q4_K_M.gguf mmproj-F16.gguf \
    --local-dir ./models/qwen3.5-4b

  # Example 2: Download MiniCPM-V 4.6 1B (Q4_K_M + mmproj)
  huggingface-cli download openbmb/MiniCPM-V-4.6-gguf \
    MiniCPM-V-4.6-Q4_K_M.gguf mmproj-MiniCPM-V-4.6-F16.gguf \
    --local-dir ./models/minicpm-v4.6-1b
  ```

#### Step 3: Launch `llama-server` Multimodal Inference Server

- **Launch from Local Files (Linux / macOS):**
  ```bash
  # Launch Qwen3.5 4B
  llama-server \
    -m ./models/qwen3.5-4b/Qwen3.5-4B-Q4_K_M.gguf \
    --mmproj ./models/qwen3.5-4b/mmproj-F16.gguf \
    --host 0.0.0.0 \
    --port 8080 \
    -ngl 99 \
    -c 8192 \
    -ctk q8_0 -ctv q8_0

  # Or launch MiniCPM-V 4.6 1B:
  # llama-server \
  #   -m ./models/minicpm-v4.6-1b/MiniCPM-V-4.6-Q4_K_M.gguf \
  #   --mmproj ./models/minicpm-v4.6-1b/mmproj-MiniCPM-V-4.6-F16.gguf \
  #   --host 0.0.0.0 --port 8080 -ngl 99 -c 8192 -ctk q8_0 -ctv q8_0
  ```
- **Windows PowerShell One-Liner:**
  ```powershell
  # Launch Qwen3.5 4B
  .\llama-server.exe -m .\models\qwen3.5-4b\Qwen3.5-4B-Q4_K_M.gguf --mmproj .\models\qwen3.5-4b\mmproj-F16.gguf --host 0.0.0.0 --port 8080 -ngl 99 -c 8192 -ctk q8_0 -ctv q8_0

  # Or launch MiniCPM-V 4.6 1B:
  # .\llama-server.exe -m .\models\minicpm-v4.6-1b\MiniCPM-V-4.6-Q4_K_M.gguf --mmproj .\models\minicpm-v4.6-1b\mmproj-MiniCPM-V-4.6-F16.gguf --host 0.0.0.0 --port 8080 -ngl 99 -c 8192 -ctk q8_0 -ctv q8_0
  ```
- **One-Command Hugging Face Pull & Serve:**
  ```bash
  # Qwen3.5 4B:
  llama-server -hf unsloth/Qwen3.5-4B-GGUF:Q4_K_M --host 0.0.0.0 --port 8080 -ngl 99 -c 8192 -ctk q8_0 -ctv q8_0

  # Or MiniCPM-V 4.6 1B:
  # llama-server -hf openbmb/MiniCPM-V-4.6-gguf:Q4_K_M --host 0.0.0.0 --port 8080 -ngl 99 -c 8192 -ctk q8_0 -ctv q8_0
  ```

**Key Launch Flags:**
- `-m`: Path to the main `.gguf` model file.
- `--mmproj`: Path to the matching `mmproj-*.gguf` vision projector (required for image inputs).
- `-ngl 99`: Offload all layers to GPU (reduce the layer count if VRAM is tight, or set `0` for CPU-only).
- `-c 8192`: Context window size (recommended ≥ `4096` for multi-frame visual analysis).
- `-ctk q8_0 -ctv q8_0`: Q8 KV cache quantization for 8 GB VRAM GPUs.
- `--host` / `--port`: Bind address and port (exposes OpenAI-compatible API at `http://localhost:8080/v1`).

**Verify the Server Is Ready:**
```bash
# Health check (returns {"status":"ok"} once the model is loaded)
curl http://localhost:8080/health

# Inspect loaded model ID
curl http://localhost:8080/v1/models
```

#### Step 4: Connect `llama.cpp` to This Project

> **Protocol Note:** By default, `modules/llm_reasoner.py` uses `ollama.Client` to call Ollama's native `/api/chat` (passing base64 images via `message["images"]`) and `/api/tags` endpoints, whereas `llama-server` exposes an **OpenAI-compatible API** (`POST /v1/chat/completions` with `image_url` base64 data URIs and `GET /v1/models`). Choose either of the two integration methods below:

##### Integration Method A: Zero Code Changes (Import GGUF into Ollama)

If you quantized or downloaded a custom `.gguf` model with `llama.cpp` (or from Hugging Face) and want to reuse the project's default Ollama client without modifying any Python code:

1. **Pull a Hugging Face GGUF directly via Ollama:**
   ```bash
   ollama pull hf.co/unsloth/Qwen3.5-4B-GGUF:Q4_K_M
   # Or MiniCPM-V 4.6 1B:
   # ollama pull hf.co/openbmb/MiniCPM-V-4.6-gguf:Q4_K_M
   ```
2. **Or register a local GGUF via a `Modelfile`:**
   Create a `Modelfile` in the model directory:
   ```dockerfile
   FROM ./Qwen3.5-4B-Q4_K_M.gguf
   # For MiniCPM-V 4.6 1B, use: FROM ./MiniCPM-V-4.6-Q4_K_M.gguf
   PARAMETER temperature 0.1
   ```
   Register the model:
   ```bash
   ollama create my-custom-vlm -f Modelfile
   ```
   > Note: For custom VLMs requiring a separate external `mmproj` file, verify that your Ollama version supports that multimodal architecture; otherwise use **Integration Method B** below to connect directly to `llama-server`.
3. Add the registered model name (e.g., `my-custom-vlm:latest`) to `AVAILABLE_MODELS` (or `DEFAULT_MODEL`) in `config.py`, then click **🔄 Refresh Model List** in **🗺 Scene Analysis**.

##### Integration Method B: Direct `llama-server` OpenAI-Compatible API (Lightweight Adapter)

To connect this project directly to the standalone `llama-server` (`http://localhost:8080/v1`) without Ollama:

1. **Install `requests`** (if not already present):
   ```bash
   pip install requests
   ```
2. **Add backend configuration in `config.py`** (under the `# Ollama / LLM 配置` section):
   ```python
   # LLM backend selector: "ollama" (default) or "llama_cpp" (direct llama-server OpenAI API)
   LLM_BACKEND = os.environ.get("LLM_BACKEND", "ollama")
   LLAMA_CPP_BASE_URL = os.environ.get("LLAMA_CPP_BASE_URL", "http://localhost:8080/v1")
   LLAMA_CPP_MODEL = os.environ.get("LLAMA_CPP_MODEL", "Qwen3.5-4B")  # or "MiniCPM-V-4.6"
   ```
3. **Add `llama-server` routing in `modules/llm_reasoner.py`:**
   - Import `requests` along with `LLM_BACKEND, LLAMA_CPP_BASE_URL, LLAMA_CPP_MODEL` from `config`.
   - Add `_to_openai_messages` and `_chat_completion` to `LLMReasoner` to convert Ollama-style `images` lists into OpenAI multimodal `image_url` payloads:
     ```python
     def _to_openai_messages(self, messages):
         """Convert Ollama-style messages (with `images`) to OpenAI multimodal format for llama-server."""
         converted = []
         for msg in messages:
             images = msg.get("images") or []
             if not images:
                 converted.append({"role": msg["role"], "content": msg.get("content", "")})
                 continue
             parts = [{"type": "text", "text": msg.get("content", "")}]
             for b64 in images:
                 parts.append({
                     "type": "image_url",
                     "image_url": {"url": f"data:image/jpeg;base64,{b64}"}
                 })
             converted.append({"role": msg["role"], "content": parts})
         return converted

     def _chat_completion(self, messages, max_tokens):
         """Unified inference call routed to either Ollama or llama-server based on LLM_BACKEND."""
         if LLM_BACKEND == "llama_cpp":
             url = f"{LLAMA_CPP_BASE_URL.rstrip('/')}/chat/completions"
             payload = {
                 "model": self.model_name or LLAMA_CPP_MODEL,
                 "messages": self._to_openai_messages(messages),
                 "temperature": LLM_TEMPERATURE,
                 "max_tokens": max_tokens,
             }
             resp = requests.post(url, json=payload, timeout=LLM_TIMEOUT)
             resp.raise_for_status()
             data = resp.json()
             return data["choices"][0]["message"]["content"]

         client = self._client()
         with ThreadPoolExecutor(max_workers=1) as executor:
             future = executor.submit(
                 client.chat,
                 model=self.model_name,
                 messages=messages,
                 options={
                     "temperature": LLM_TEMPERATURE,
                     "num_predict": max_tokens,
                 },
             )
             response = future.result(timeout=LLM_TIMEOUT)
         return response.get("message", {}).get("content", "")
     ```
   - Replace the 5 `client.chat(...)` calls in `reason`, `describe_scene`, `detect_scene_objects`, `evaluate_and_describe`, and `describe_no_target_scene` with `response_text = self._chat_completion(messages, <CORRESPONDING_MAX_TOKENS>)`.
   - Add a `llama_cpp` branch at the top of `LLMReasoner.test_connection(self)` so **🔄 Refresh Model List** detects models served by `llama-server`:
     ```python
     def test_connection(self):
         """Test LLM backend connectivity (supports both Ollama and llama-server)."""
         if LLM_BACKEND == "llama_cpp":
             try:
                 url = f"{LLAMA_CPP_BASE_URL.rstrip('/')}/models"
                 resp = requests.get(url, timeout=10)
                 resp.raise_for_status()
                 data = resp.json()
                 items = data.get("data", data) if isinstance(data, dict) else data
                 available = [m.get("id") for m in items if isinstance(m, dict) and m.get("id")]
                 return True, available or [LLAMA_CPP_MODEL]
             except Exception as e:
                 return False, str(e)
         # ... keep existing Ollama client.list() logic unchanged
     ```
4. **Launch the Platform Pointed at `llama-server`:**
   - **Windows PowerShell:**
     ```powershell
     $env:LLM_BACKEND="llama_cpp"
     $env:LLAMA_CPP_BASE_URL="http://localhost:8080/v1"
     python app.py
     ```
   - **Linux / macOS:**
     ```bash
     LLM_BACKEND=llama_cpp LLAMA_CPP_BASE_URL=http://localhost:8080/v1 python app.py
     ```
   Open `http://127.0.0.1:7860` → **🗺 Scene Analysis** → click **🔄 Refresh Model List** and verify that the model served by `llama-server` is listed.

---

### Troubleshooting

1. **Out-of-Memory (OOM) or Slow Inference on 8 GB VRAM:**
   - Enable Q8 KV cache quantization (`OLLAMA_KV_CACHE_TYPE=q8_0` + `OLLAMA_FLASH_ATTENTION=1` for Ollama; `-ctk q8_0 -ctv q8_0` for `llama-server`).
   - Select **Fast** or **Balanced** precision in **🗺 Scene Analysis** (which enables FA-TG-FVTC Montage single-image fusion), and prefer compact models such as `qwen3.5:4b` or `minicpm-v4.6:1b`.
2. **LLM Request Timeout:**
   - Increase `LLM_TIMEOUT` in `config.py` (default `120` seconds; try `180` or `300` for cold model loads or remote inference).
3. **`llama-server` Ignores Images or Returns Multimodal Errors:**
   - Verify that `--mmproj <mmproj.gguf>` matches the exact model family/version and that context length `-c` is at least `4096`.
4. **Running Without Ollama or `llama-server`:**
   - Fully supported. The built-in Tiers 0–5 graceful degradation chain automatically falls back to the Layer 1 deterministic rule engine without crashing.

---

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
│   ├── llm_reasoner.py         # Layer 2 decision-making: Multimodal LLM reasoner (Ollama default; extensible to llama.cpp)
│   ├── threat_evaluator.py     # Two-layer decision orchestrator (bilateral bounds + joint partial-order RoE constraint + Tiers 0–5 fallback chain)
│   ├── token_compressor.py     # TG-FVTC & FA-TG-FVTC visual token compression and Montage fusion
│   └── visualizer.py           # High-resolution image annotation and statistical chart rendering
├── prompts/                    # Custom prompt templates directory
├── data/                       # User videos and persistent restricted-zone directory
└── output/                     # Evaluation output directory
```

---

## 🖥️ Graphical Interface Workflow

1. **📹 Detection & Tracking:** Select or confirm the YOLO `.pt` weight path → upload a UAV video → adjust the confidence threshold → click **▶ Start Detection & Tracking** to view detection previews and `track.txt` trajectory outputs.
2. **🗺 Scene Analysis:**
   - **Intelligent Recognition:** Select recognition precision (Fast / Balanced / Accurate / Raw Image) and a local multimodal vision model → click **🔍 Analyze Scene** → adjust each object's risk level (`L1`–`L4`) in the table below → click **✅ Generate Zones** to convert them into restricted zones and overlay them on the image.
   - **Manual Management:** Expand **🛠 Manually Manage Restricted Zones** at the bottom to pick polygon vertices by clicking directly on the scene image or enter coordinates to add/delete zones.
3. **🎯 Threat Assessment:** Check **Enable LLM Reasoning** → click **🔍 Run Threat Assessment** to inspect the threat-level distribution chart, detailed reasoning process, target trajectory plots, and structured natural-language scene description (videos with no UAVs automatically output a video-level "None" risk result).
4. **📊 Results Playback:** Drag the sampled-frame slider to inspect video keyframes overlaid with restricted zones and color-coded target threat levels (red = High, orange = Medium, green = Low).
