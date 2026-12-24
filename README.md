# Local Cybersecurity AI Setup (Windows)

A single-laptop, offline-capable AI workbench for cybersecurity study (both authorized lab/TryHackMe attack-side practice and defensive log/rule analysis), tuned for **6 GB VRAM / 16 GB RAM** with **0 MB idle VRAM**.

> **Setting this up with an AI Agent?**
> Give your AI coding agent this repository along with **`AGENT_SETUP.md`** (located at `C:\AI\AGENT_SETUP.md`). Tell it:
> *"Follow `AGENT_SETUP.md` step by step to install, configure, and verify this Windows local cybersecurity AI setup under `C:\AI`."*

---

## 1. Hardware & Directory Layout

* **Laptop:** Acer Predator PHN16-71 (BIOS V1.20 UEFI)
* **OS:** Windows 11 Pro 64-bit (Build 26300 / 10.0.26100.10253)
* **CPU:** 13th Gen Intel Core i7-13700HX (24 logical CPUs: 8 P-cores + 8 E-cores, ~2.1 GHz base)
* **GPU:** NVIDIA GeForce RTX 4050 Laptop GPU (`AD107`, **5920 MB dedicated VRAM** / 8054 MB shared, Driver `32.0.16.2147`, WDDM 3.2, HAGS enabled)
* **RAM:** 16 GB (`16384 MB`, `16108 MB` usable by OS)
* **Storage:** 1 TB NVMe SSD (`Micron_3400_MTFDKBA1T0TFH`, `975.6 GB` total / `290.2 GB` free on `C:`)

```text
C:\AI\
├── .webui-key\
│   └── key.txt       # Persistent Open WebUI secret key (NEVER commit to GitHub)
├── llama\            # llama.cpp CUDA 12 binaries (llama-server.exe, llama-bench.exe, cudart DLLs)
├── llama-swap\       # llama-swap.exe + config.yaml
├── models\           # All downloaded .gguf model files (NEVER commit to GitHub)
├── start-ai.bat      # Optional double-click launcher for llama-swap
├── .gitignore        # Protects models, executables, and .webui-key/ from Git
├── AGENT_SETUP.md    # Step-by-step runbook for any AI agent to rebuild this stack
└── README.md         # This file
```

---

## 2. Models Selected (One on GPU at a Time)

| `llama-swap` Profile | Role | Model & Recommended Quant | Approx. Size | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`quick`** | Fast lookups & general chat | `KAINE-Qwen3.5-4B-abliterated.Q4_K_M.gguf` (`kaineone/Qwen3.5-4B-abliterated-GGUF`) | ~2.6 GB | Fits completely in 6 GB VRAM (`-ngl 99`). Thinking off. |
| **`attack`** | Attack-side lab work (fast) | `Qwen3.5-9B-abliterated-Q3_K_L.gguf` (`Abiray/Qwen3.5-9B-abliterated-GGUF`) | ~4.8 GB | Uses `--fit on --fit-target 512` to minimize RAM spill. Thinking off. |
| **`attack-think`** | Attack-side lab work (deep reasoning) | Same `Qwen3.5-9B-abliterated-Q3_K_L.gguf` file | 0 GB extra | Separate profile with `--reasoning on` and a `1500`-token thinking cap. |
| **`defend`** | Defense, logs, MITRE ATT&CK | `Foundation-Sec-8B-Instruct-q4_k_m.gguf` (`Mungert/Foundation-Sec-8B-Instruct-GGUF`) | 5.06 GB | Uses Flash Attention + `q8_0` KV cache for 8K context. Pair with Sigma/YARA rules for PowerShell. |

*Skip `mmproj` files unless you plan to feed screenshots into chat later.*

---

## 3. Architecture Overview

* **Backend (`llama-swap` + `llama-server.exe`):** Listens strictly on `127.0.0.1:8080`. Launches a fresh `llama-server.exe` on demand and terminates it completely on model switch or after `ttl: 300` seconds idle—returning GPU VRAM to **0 MB**.
* **Frontend (Open WebUI in Docker Desktop):** Runs `ghcr.io/open-webui/open-webui:main` (includes local CPU `SentenceTransformers` + ChromaDB; do **not** use `:slim`). Listens strictly on `127.0.0.1:3000` and talks to Windows `llama-swap` via `http://host.docker.internal:8080/v1`.
* **WSL2 RAM Cap (`%USERPROFILE%\.wslconfig`):** Capped at `memory=4GB` / `swap=4GB` with `autoMemoryReclaim=gradual` so Docker never squeezes your 16 GB RAM.
* **Secret Key:** Stored at `C:\AI\.webui-key\key.txt` so login sessions survive container updates.

---

## 4. `C:\AI\llama-swap\config.yaml`

Make sure every `.gguf` filename matches `dir C:\AI\models` character-for-character. Use **2 spaces** per indent (no Tabs) and forward slashes inside double quotes:

```yaml
healthCheckTimeout: 180
startPort: 10001

macros:
  llama: >-
    "C:/AI/llama/llama-server.exe"
    --host 127.0.0.1
    --port ${PORT}
    --parallel 1
    --cache-ram 512
    --threads 8

models:
  quick:
    ttl: 300
    cmd: |
      ${llama}
      -m "C:/AI/models/KAINE-Qwen3.5-4B-abliterated.Q4_K_M.gguf"
      -c 8192
      -ngl 99
      --reasoning off
      --temp 0.7 --top-p 0.8 --top-k 20 --min-p 0.0
      --presence-penalty 1.5 --repeat-penalty 1.0

  attack:
    ttl: 300
    cmd: |
      ${llama}
      -m "C:/AI/models/Qwen3.5-9B-abliterated-Q3_K_L.gguf"
      -c 4096
      --fit on --fit-target 512
      --reasoning off
      --temp 0.7 --top-p 0.8 --top-k 20 --min-p 0.0
      --presence-penalty 1.5 --repeat-penalty 1.0

  attack-think:
    ttl: 300
    cmd: |
      ${llama}
      -m "C:/AI/models/Qwen3.5-9B-abliterated-Q3_K_L.gguf"
      -c 6144
      --fit on --fit-target 512
      --jinja
      --reasoning on
      --reasoning-format deepseek
      --reasoning-budget 1500
      --reasoning-budget-message "Time is up. Give the final answer now."
      --temp 0.6 --top-p 0.95 --top-k 20 --min-p 0.0
      --presence-penalty 0.0 --repeat-penalty 1.0

  defend:
    ttl: 300
    cmd: |
      ${llama}
      -m "C:/AI/models/Foundation-Sec-8B-Instruct-q4_k_m.gguf"
      -c 8192
      --fit on --fit-target 512
      --flash-attn on
      --cache-type-k q8_0
      --cache-type-v q8_0
```

---

## 5. Daily Launch, Stop & Update Commands

**1. Start `llama-swap` (Command Prompt, local-only):**
```cmd
cd /d C:\AI\llama-swap
llama-swap.exe --config C:\AI\llama-swap\config.yaml --listen 127.0.0.1:8080
```
* Dashboard / Playground: `http://127.0.0.1:8080/ui/`
* Logs: `http://127.0.0.1:8080/logs`
* OpenAI-compatible API: `http://127.0.0.1:8080/v1`

**2. Start / Stop Open WebUI (Docker, PowerShell):**
* Web UI: `http://127.0.0.1:3000`
```powershell
docker start open-webui
docker stop open-webui
```

**3. First-time / clean Open WebUI container launch (PowerShell):**
```powershell
$key = (Get-Content "C:\AI\.webui-key\key.txt" -Raw).Trim()
docker run -d -p 127.0.0.1:3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data -e OPENAI_API_BASE_URL="http://host.docker.internal:8080/v1" -e OPENAI_API_KEY="sk-local" -e ENABLE_OLLAMA_API="false" -e WEBUI_SECRET_KEY="$key" --name open-webui --restart unless-stopped ghcr.io/open-webui/open-webui:main
```

**4. Update Open WebUI later (keeps all chats & notes in the `open-webui` volume):**
```powershell
docker pull ghcr.io/open-webui/open-webui:main
docker rm -f open-webui
# Re-run the docker run command from #3 above
```

---

## 6. RAG Configuration (Open WebUI — CPU Only, 0 MB VRAM)

Configured under **Admin Panel → Settings → Documents**:

| Section | Setting | Value |
| :--- | :--- | :--- |
| **Embedding** | Engine | `Default (SentenceTransformers)` (CPU inside container) |
| **Embedding** | Model | `sentence-transformers/all-MiniLM-L6-v2` |
| **Embedding** | Batch Size | `16` |
| **Content Extraction** | Text Splitter | `Token (Tiktoken)` |
| **Content Extraction** | Markdown Header Text Splitter | `On` |
| **Content Extraction** | Chunk Size / Overlap / Min Target | `500` / `50` / `250` |
| **Retrieval** | Full Text Threshold | `0` (`Always Use Full Text`: `Off`) |
| **Retrieval** | Hybrid Search | `On` (`Enrich Hybrid Search Text`: `On`) |
| **Retrieval** | Reranking Model | Empty (cosine similarity) |
| **Retrieval** | Top K / Top K Reranker | `8` / `3` |
| **Retrieval** | BM25 Weight | `Default` (`0.5`; slide to `0.65–0.7` for exact IDs/CVEs) |

**Small-model RAG rule (Admin Panel → Settings → Models → Model Defaults):**
* Set **Function Calling** to **`Legacy`** (automatically enables **`Preload files`**) so small 4B–9B models always receive retrieved snippets instead of forgetting to call a search tool.

**Starter Knowledge Bases (whenever you are ready to add docs):**
* **OWASP Web Security Testing Guide** (`https://github.com/OWASP/wstg`) — Markdown format (cleaner than huge PDFs).
* **SigmaHQ Rules** (`https://github.com/SigmaHQ/sigma`) — start with 10–20 relevant `.yaml` rules.

---

## 7. Benchmarking Commands (`llama-bench.exe`)

*Stop `llama-swap` (`Ctrl + C`) before running `llama-bench.exe`.*

```cmd
cd /d C:\AI\llama
llama-bench.exe -m C:\AI\models\KAINE-Qwen3.5-4B-abliterated.Q4_K_M.gguf -ngl 99 -p 512 -n 128 -r 1
llama-bench.exe -m C:\AI\models\Qwen3.5-9B-abliterated-Q3_K_L.gguf -ngl 20,24,26,28,30,32 -t 8 -p 512 -n 128 -r 1
llama-bench.exe -m C:\AI\models\Qwen3.5-9B-abliterated-Q3_K_L.gguf -ngl 28 -t 4,6,8,12,16 -p 512 -n 128 -r 1
```

---

## 8. `.gitignore` & GitHub Hygiene

Make sure `C:\AI\.gitignore` includes `.webui-key/` so your secret key is never pushed:

```gitignore
models/
*.gguf
*.bin
*.safetensors
llama/*
!llama/models.ini
llama-swap/*
!llama-swap/config.yaml
.webui-key/
*.exe
*.dll
*.zip
*.7z
*.log
*.db
*.sqlite
*.sqlite3
venv/
.venv/
__pycache__/
data/
.env
.env.*
*.key
*.pem
```

---

## 9. Safety & Lab Rules

* Keep `--host 127.0.0.1`, `--listen 127.0.0.1:8080`, and `-p 127.0.0.1:3000:8080` strictly localhost-only.
* Use `attack` and `attack-think` **only** on your own offline VMs or authorized targets (e.g., TryHackMe rooms).
* Read every generated command before running it—execute unfamiliar lab scripts inside snapshot-backed VMs, never on your host Windows OS.
* Treat `defend` outputs on PowerShell/scripts as second opinions; verify against Sigma/YARA rules, deobfuscators, or Event Logs.
* Never upload real passwords, API keys, `.env` files, or confidential logs into Knowledge Bases.

---

## 10. Setup Status & Optional Next Steps

* [x] **Step 1:** Run one model locally with `llama-server.exe` (CUDA) on Windows
* [x] **Step 2:** Configure `llama-swap` with `quick`, `attack`, `attack-think`, and `defend` profiles + benchmarking commands
* [x] **Step 3:** Clean Docker install of Open WebUI (`:main`) connected to `llama-swap`, persistent key at `C:\AI\.webui-key\key.txt`, and CPU RAG configured (`all-MiniLM-L6-v2`, Chunk Size `500`, Hybrid Search `On`, Legacy/`Preload files`)
* [ ] **Optional (Later):** Upload starter docs into `THM-Notes` & `Sigma-Rules` Knowledge Bases
* [ ] **Step 4 (Later):** Build a small auto-router script to pick the right model profile automatically