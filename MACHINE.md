# Machine

- Where: this computer
- Connection: none, the commands run here

## Inventory

- **OS / architecture:** Debian GNU/Linux 13 (trixie), x86_64, kernel 6.12.122+deb13-amd64
- **CPU:** AMD FX(tm)-8320 Eight-Core Processor, 8 cores / 8 threads, 1 socket
- **RAM:** 15 GiB total, ~5.9 GiB available (swap: 976 MiB total, 58 MiB free)
- **GPU:** AMD Radeon R7 260X/360 (Bonaire XTX, PCI 01:00.0), 2 GB dedicated VRAM (2048 MB; ~1.4 GB in use, ~693 MB free), discrete GPU (not unified memory)
- **GPU driver:** amdgpu kernel driver, Mesa 25.0.7 (OpenGL 4.6, radeonsi/ACO)
- **Disk:** `/` 97 GB total, 33 GB free (65% used); `/home` 818 GB total, 454 GB free (42% used)
- **Docker:** Docker Engine 29.10.2, running; Docker Compose v2.15.1 installed
- **Inference engines:** Ollama 0.40.21 installed and running on `127.0.0.1:11434`; installed models: `lfm3:latest` (`lfm3:1.7b-q4_K_M`, 1.1 GB); no model currently loaded. No other inference servers (llama.cpp, vLLM, etc.) found installed or listening.

## Proposal

- **Engine / version:** llama.cpp **v1.2.0** (`ghcr.io/ggml-org/llama.cpp:server-v1.2.0`, official CPU-only Docker image, `linux/amd64`). LFM3 GGUF requires llama.cpp b11960 / v0.8.0 or newer.
- **Runtime:** Docker container, not a system install. The existing Ollama service on `127.0.0.1:11434` is left untouched. The CPU-only image is used deliberately even though a GPU exists (2 GB VRAM is not enough and would be shared with the desktop).
- **Model:** `LiquidAI/LFM3-1.7B-GGUF` -> `LFM3-1.7B-Q4_K_M.gguf` (1,099,627,808 bytes, ~1.02 GiB).
- **Quantization:** `Q4_K_M` (GGUF).
- **Context size:** 32768 tokens (`-c 32768`).
- **Concurrency:** 1 user at a time (`--parallel 1`).
- **Port:** 8000, same inside and outside the container (`--host 0.0.0.0 --port 8000`, published as `8000:8000`). Port 8000 was checked and is free.
- **Sampling parameters (vendor defaults):** `--temp 0.1 --top-k 50 --repeat-penalty 1.1`.
- **Reasoning disabled at model level:** run the server with `--jinja --reasoning off` (optionally plus `--reasoning-budget 0` as defense-in-depth). In llama.cpp v1.2.0, `--reasoning off` sets `enable_thinking=false` in the chat-template kwargs; the LFM3 template then prefills an empty `<think></think>` block in the assistant generation prompt, so the model starts directly on the answer instead of producing reasoning that is hidden afterwards.
- **Disk:** Docker store is on `/` (33 GB free); model (~1.1 GB) plus CPU image (~0.3 GB compressed, ~1 GB uncompressed) need under ~2.5 GB, which fits easily. Model weights can be bind-mounted read-only into the container.
- **Memory accounting against available RAM (~5.8-5.9 GiB available, not total 15 GiB):**
  - Weights (Q4_K_M): ~1.02 GiB.
  - KV cache at f16: 4 KV heads x 128 head_dim x 2 bytes x 2 (K+V) = 2 KiB per token per attention layer.
    - 6 full-attention layers x 32768 tokens: ~384 MiB.
    - 5 sliding-attention layers x 256-token window: ~2.5 MiB.
    - Attention KV total: ~387 MiB (conservative upper bound if all 11 attention layers kept full 32k context: ~704 MiB).
    - 13 convolution layers and recurrent/conv state: negligible at this context.
  - Compute / activation buffers and runtime overhead: ~0.2-0.4 GiB.
  - **Total estimate: ~1.6-2.0 GiB** (conservative worst case with the 704 MiB KV bound: ~2.3 GiB), comfortably below the ~5.8-5.9 GiB available and leaving headroom for the existing Ollama process and system.
- **Example command (for reference, not executed yet):** `docker run -d --name lfm3 --restart unless-stopped -p 8000:8000 -v <model-dir>:/models:ro ghcr.io/ggml-org/llama.cpp:server-v1.2.0 -m /models/LFM3-1.7B-Q4_K_M.gguf --jinja --reasoning off --reasoning-budget 0 -c 32768 --parallel 1 --host 0.0.0.0 --port 8000 --temp 0.1 --top-k 50 --repeat-penalty 1.1`

## Deployed

- **Date:** 2026-12-21
- **Engine / version:** llama.cpp v1.2.0 (`ghcr.io/ggml-org/llama.cpp:server-v1.2.0`, CPU-only Docker image)
- **Model (`/v1/models` id):** `/models/LFM3-1.7B-Q4_K_M.gguf`
- **Port:** 8000 (published on `127.0.0.1:8000`)
- **API key required:** no
- **Test throughput:** 4.02 tokens/s (61 completion tokens in 14.93 s for the prompt "Write three sentences about the sea.")
