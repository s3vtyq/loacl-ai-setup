# Local Cybersecurity AI Setup (Windows)

A single-laptop, offline-capable AI workbench for cybersecurity study (both authorized lab/TryHackMe attack-side practice and defensive log/rule analysis), tuned for **6 GB VRAM / 16 GB RAM**.

---

## 1. Hardware & Directory Layout

* **Laptop:** Intel Core i7-13700HX (8 P-cores + 8 E-cores), NVIDIA RTX 4050 (**6 GB VRAM**), **16 GB RAM**, 1 TB SSD
* **OS:** Windows

```text
C:\AI\
├── llama\          # llama.cpp CUDA 12 binaries (llama-server.exe, llama-bench.exe, cudart DLLs)
├── llama-swap\     # llama-swap.exe + config.yaml
├── models\         # All downloaded .gguf model files
├── start-ai.bat    # Optional double-click launcher
└── README.md       # This file
```

*(Note: All paths in configs below are updated to use `C:\AI\models\` instead of `C:\models\`.)*

---

## 2. Models Selected (One on GPU at a Time)

| `llama-swap` Profile | Role | Model & Recommended Quant | Approx. Size | Notes |
|---|---|---|---|---|
| **`quick`** | Fast lookups & general chat | `KAINE-Qwen3.5-4B-abliterated.Q4_K_M.gguf` (`kaineone/Qwen3.5-4B-abliterated-GGUF`) | ~2.6 GB | Fits completely in 6 GB VRAM (`-ngl 99`). Thinking off. |
| **`attack`** | Attack-side lab work (fast) | `Qwen3.5-9B-abliterated-Q3_K_L.gguf` (`Abiray/Qwen3.5-9B-abliterated-GGUF`) | ~4.8 GB | Uses `--fit on --fit-target 512` to minimize RAM spill. Thinking off. |
| **`attack-think`** | Attack-side lab work (deep reasoning) | Same `Qwen3.5-9B-abliterated-Q3_K_L.gguf` file | 0 GB extra | Same weights, separate profile with `--reasoning on` and a `1500`-token thinking cap. |
| **`defend`** | Defense, logs, MITRE ATT&CK | `Foundation-Sec-8B-Instruct-q4_k_m.gguf` (`Mungert/Foundation-Sec-8B-Instruct-GGUF`) | 5.06 GB | Uses Flash Attention + `q8_0` KV cache to fit 8K context. Pair with Sigma/YARA/deobfuscators for PowerShell (known weaker vs. obfuscation than its base model). |

*Always skip `mmproj` files unless you plan to feed screenshots into chat later.*

---

## 3. Why `llama-swap` Instead of `models.ini`

* Built-in `llama-server` router mode (`models.ini` + `--sleep-idle-seconds`) unloads model weights, but can leave the CUDA worker process alive in VRAM.
* **`llama-swap`** launches a fresh `llama-server.exe` on demand and **terminates the process completely** on model switch or after `ttl: 300` seconds idle—returning GPU VRAM to **0 MB**.

---

## 4. Current `C:\AI\llama-swap\config.yaml`

Make sure every `.gguf` filename below matches `dir C:\AI\models` character-for-character. Use **2 spaces** per indent (no Tabs) and forward slashes inside double quotes:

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

**Key tuning notes:**
* **`--threads 8`:** Targets the i7-13700HX's 8 fast P-cores without slowing down on E-cores during partial RAM spillover.
* **`--cache-ram 512`:** Caps host-RAM prompt caching at 512 MB instead of the 8 GB default.
* **`--presence-penalty 0.0`** on `attack-think` prevents penalizing repeated variable names/flags in scripts.
* If `defend` pauses noticeably before replying, remove `--flash-attn on`, `--cache-type-k q8_0`, and `--cache-type-v q8_0`.

---

## 5. Daily Launch & Verification Commands

**Validate config:**
```cmd
cd C:\AI\llama-swap
llama-swap.exe -validate --config C:\AI\llama-swap\config.yaml
```

**Start `llama-swap` (local-only!):**
```cmd
cd C:\AI\llama-swap
llama-swap.exe --config C:\AI\llama-swap\config.yaml --listen 127.0.0.1:8080
```

* **Dashboard / Playground UI:** `http://127.0.0.1:8080/ui/`
* **Logs (for troubleshooting):** `http://127.0.0.1:8080/logs`
* **OpenAI-compatible API endpoint (for Step 3 Open WebUI):** `http://127.0.0.1:8080/v1`
* **Check VRAM / verify 0 MB idle unload:** Run `nvidia-smi` in a second Command Prompt window.

---

## 6. Benchmarking Commands (`llama-bench.exe`)

*Stop `llama-swap` (`Ctrl + C`) before running `llama-bench.exe`.*

```cmd
cd C:\AI\llama

:: 4B baseline (all layers on GPU)
llama-bench.exe -m C:\AI\models\KAINE-Qwen3.5-4B-abliterated.Q4_K_M.gguf -ngl 99 -p 512 -n 128 -r 1

:: Sweep GPU layers on 9B to find the sweet spot before VRAM spillover
llama-bench.exe -m C:\AI\models\Qwen3.5-9B-abliterated-Q3_K_L.gguf -ngl 20,24,26,28,30,32 -t 8 -p 512 -n 128 -r 1

:: Compare CPU thread counts (replace 28 with your winning -ngl)
llama-bench.exe -m C:\AI\models\Qwen3.5-9B-abliterated-Q3_K_L.gguf -ngl 28 -t 4,6,8,12,16 -p 512 -n 128 -r 1
```

---

## 7. Safety & Lab Rules

* Keep `--host 127.0.0.1` and `--listen 127.0.0.1:8080` at all times so Wi-Fi peers cannot access your uncensored models.
* Use `attack` and `attack-think` **only** on your own offline VMs or authorized targets (e.g., TryHackMe rooms).
* Read every generated command before running it—and execute unfamiliar lab scripts inside snapshot-backed VMs, never on your host Windows OS.
* Treat `defend` outputs on PowerShell/scripts as second opinions; verify against Sigma/YARA rules, deobfuscators, or logs.

---

## 8. Progress Checklist & Next Session

- [x] **Step 1:** Run one model locally with `llama-server.exe` (CUDA) on Windows
- [x] **Step 2:** Configure `llama-swap` with `quick`, `attack`, `attack-think`, and `defend` profiles + benchmarking commands
- [ ] **Step 3 (Next Session):** Install lightweight **Open WebUI** (native `pip`/`uv` or Docker `:slim`), connect to `http://127.0.0.1:8080/v1`, and add CPU-based RAG embeddings for TryHackMe notes, OWASP Testing Guide, MITRE ATT&CK, and Sigma rules
- [ ] **Step 4 (Later):** Build a small auto-router script to pick the right model profile automatically