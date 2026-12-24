## name: setup-local-cyber-ai-windows
description: Automated setup and verification runbook for a local, zero-idle-VRAM multi-model cybersecurity AI workbench (llama.cpp CUDA + llama-swap + Open WebUI Docker) on a Windows 11 laptop with 6 GB VRAM and 16 GB RAM.

# Agent Setup Runbook: Local Cybersecurity AI (Windows)

Follow this runbook sequentially when asked to set up, repair, or migrate the user's local cybersecurity AI workbench under `C:\AI`.

## Target Environment Constraints

* **Laptop:** Acer Predator PHN16-71 (BIOS V1.20 UEFI)
* **OS:** Windows 11 Pro 64-bit (Build 26300 / 10.0.26100.10253) — PowerShell + Command Prompt
* **CPU:** 13th Gen Intel Core i7-13700HX (24 logical CPUs: 8 P-cores + 8 E-cores, ~2.1 GHz base)
* **GPU:** NVIDIA GeForce RTX 4050 Laptop GPU (`AD107`, **5920 MB dedicated VRAM** / 8054 MB shared, Driver `32.0.16.2147`, WDDM 3.2, HAGS enabled)
* **Memory:** 16 GB RAM (`16384 MB`, `16108 MB` usable by OS)
* **Storage:** 1 TB NVMe SSD (`Micron_3400_MTFDKBA1T0TFH`, `975.6 GB` total / `290.2 GB` free on `C:`)
* **Root Directory:** `C:\AI`
* **Key Security Rule:** Bind **all** services strictly to `127.0.0.1` (never `0.0.0.0`). Never commit `models/`, `.exe`/`.dll` binaries, or `.webui-key/` to Git.

## Directory Contract

```text
C:\AI\
├── .webui-key\key.txt
├── llama\              # llama-server.exe, llama-bench.exe, CUDA runtime DLLs
├── llama-swap\         # llama-swap.exe, config.yaml
├── models\             # .gguf model files (no mmproj files required)
├── .gitignore
├── README.md
└── AGENT_SETUP.md
```

## Non-Negotiable Architecture Decisions

1. **Use `llama-swap` (not `llama-server` router mode / `models.ini`):** Router mode's `--sleep-idle-seconds` can leave worker CUDA contexts resident in VRAM. `llama-swap` terminates `llama-server.exe` completely on switch or idle TTL, returning VRAM to 0 MB.
2. **Use `ghcr.io/open-webui/open-webui:main` in Docker (not `:slim`):** `:slim` omits PyTorch, `SentenceTransformers`, and embedded ChromaDB, breaking self-contained local CPU RAG.
3. **Cap WSL2 RAM via `%USERPROFILE%\.wslconfig`:** Set `memory=4GB`, `swap=4GB`, `autoMemoryReclaim=gradual` to protect the 16 GB host RAM when 9B models spill over VRAM.
4. **Explicitly set `--threads 8`** on `llama-server.exe` (i7-13700HX has 8 fast P-cores).
5. **Explicitly pass `--port ${PORT}` and `--host 127.0.0.1`** in `llama-swap` (`llama-server` defaults to port `9931` in newer builds).

## Step-by-Step Execution Checklist

### Step 1: Verify Prerequisites

1. Confirm NVIDIA driver & CUDA version: `nvidia-smi` (note CUDA version in top-right).
2. Confirm Docker Desktop is installed and running with the WSL2 backend: `docker version`.
3. Create folders if missing:
   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\AI\llama","C:\AI\llama-swap","C:\AI\models","C:\AI\.webui-key" | Out-Null
   ```

### Step 2: Configure WSL2 RAM Cap

If `%USERPROFILE%\.wslconfig` does not exist, create it and restart WSL:
```powershell
@"
[wsl2]
memory=4GB
swap=4GB
autoMemoryReclaim=gradual
"@ | Set-Content "$env:USERPROFILE\.wslconfig"
wsl --shutdown
```
Restart Docker Desktop and wait until the engine reports healthy.

### Step 3: Populate Binaries & Models

1. **llama.cpp CUDA 12:** Download the latest Windows x64 CUDA 12 build AND matching `cudart` runtime DLL zip from `https://github.com/ggml-org/llama.cpp/releases`. Extract **both** directly into `C:\AI\llama\` (no nested subfolder).
2. **llama-swap:** Download `llama-swap_<version>_windows_amd64.zip` from `https://github.com/mostlygeek/llama-swap/releases`, verify SHA-256 if available, and extract `llama-swap.exe` into `C:\AI\llama-swap\`.
3. **Models (into `C:\AI\models\`, skip `mmproj` files):**
   * `kaineone/Qwen3.5-4B-abliterated-GGUF` → `KAINE-Qwen3.5-4B-abliterated.Q4_K_M.gguf`
   * `Abiray/Qwen3.5-9B-abliterated-GGUF` → `Qwen3.5-9B-abliterated-Q3_K_L.gguf`
   * `Mungert/Foundation-Sec-8B-Instruct-GGUF` → `Foundation-Sec-8B-Instruct-q4_k_m.gguf`
4. Run `Get-ChildItem C:\AI\models` and ensure filenames match `config.yaml` character-for-character.

### Step 4: Write `C:\AI\llama-swap\config.yaml`

Use forward slashes inside double quotes and 2-space indentation:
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

Validate with:
```cmd
C:\AI\llama-swap\llama-swap.exe -validate --config C:\AI\llama-swap\config.yaml
```

Launch (bound strictly to localhost):
```cmd
C:\AI\llama-swap\llama-swap.exe --config C:\AI\llama-swap\config.yaml --listen 127.0.0.1:8080
```

### Step 5: Generate Persistent Open WebUI Secret Key & Run Container

Only generate a new key if `C:\AI\.webui-key\key.txt` does not already exist:
```powershell
$keyPath = "C:\AI\.webui-key\key.txt"
if (-not (Test-Path $keyPath)) {
    $bytes = New-Object byte[] 32
    [System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
    [BitConverter]::ToString($bytes).Replace("-", "").ToLower() | Set-Content $keyPath -NoNewline
}
$key = (Get-Content $keyPath -Raw).Trim()

docker run -d `
  -p 127.0.0.1:3000:8080 `
  --add-host=host.docker.internal:host-gateway `
  -v open-webui:/app/backend/data `
  -e OPENAI_API_BASE_URL="http://host.docker.internal:8080/v1" `
  -e OPENAI_API_KEY="sk-local" `
  -e ENABLE_OLLAMA_API="false" `
  -e WEBUI_SECRET_KEY="$key" `
  --name open-webui `
  --restart unless-stopped `
  ghcr.io/open-webui/open-webui:main
```

### Step 6: End-to-End Verification Tests

Run all four checks before reporting completion:

1. **Host API:** `(Invoke-RestMethod "http://127.0.0.1:8080/v1/models").data.id` → must return `quick`, `attack`, `attack-think`, `defend`.
2. **Container-to-Host Bridge:** `docker exec open-webui curl -s http://host.docker.internal:8080/v1/models` → must return the same 4 model IDs.
3. **Web UI Reachable:** `http://127.0.0.1:3000` loads the login / Create Admin Account screen.
4. **Idle VRAM Release:** Send one prompt to `quick`, unload via `http://127.0.0.1:8080/ui/` (or wait `ttl: 300`), and confirm with `nvidia-smi` that `llama-server.exe` is gone from GPU processes.

### Step 7: RAG Settings (Configure in Open WebUI Admin UI)

Under **Admin Panel → Settings → Documents**:

* **Embedding Model Engine:** `Default (SentenceTransformers)` (CPU inside container)
* **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`
* **Markdown Header Text Splitter:** `On`
* **Chunk Size:** `500` (Overlap: `50`, Min Target: `250`)
* **Hybrid Search:** `On`
* **Top K:** `8` / **Top K Reranker:** `3`
* **Function Calling (Model Defaults):** `Legacy` (enables `Preload files` for small 4B–9B models)