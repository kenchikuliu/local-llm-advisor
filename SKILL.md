---
name: local-llm-advisor
description: Combine whichllm model recommendation with whatcanirun benchmark validation for local LLM setup. Use when Codex needs to advise what LLMs a user's GPU/CPU/RAM can run, choose GGUF quantization, plan Ollama/LM Studio/llama.cpp usage, compare GPU upgrades, validate local inference speed, or turn local hardware into a practical model-running workflow.
---

# Local LLM Advisor

## Overview

Use this skill to turn a user's actual hardware into a practical local LLM plan. Combine two roles:

- `whichllm`: recommend and plan models from hardware, live Hugging Face data, benchmark evidence, VRAM fit, and speed estimates.
- `whatcanirun`: run standardized local benchmark bundles when the platform/runtime supports it, then optionally submit results.

## Workflow

1. Inspect hardware before recommending anything.
2. Use `whichllm` for candidate selection, quantization, fit type, estimated tok/s, and upgrade planning.
3. Translate the top candidates into a concrete runtime plan: Ollama, LM Studio, llama.cpp, or Python.
4. Use `whatcanirun` only for empirical benchmark validation when the environment supports it.
5. Report the result as an actionable setup, not just a model list.

## Hardware Discovery

Prefer direct hardware commands over guessing from conversation.

On Windows:

```powershell
nvidia-smi --query-gpu=name,memory.total,driver_version,compute_cap --format=csv,noheader
Get-CimInstance Win32_Processor | Select-Object Name,NumberOfCores,NumberOfLogicalProcessors
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PSDrive -PSProvider FileSystem | Select-Object Name,Free,Used
```

On Linux:

```bash
nvidia-smi --query-gpu=name,memory.total,driver_version,compute_cap --format=csv,noheader
lscpu
free -h
df -h
```

On macOS:

```bash
system_profiler SPHardwareDataType SPDisplaysDataType
sysctl -n hw.memsize
```

Summarize hardware in practical terms: GPU model, VRAM, RAM, CPU, free disk, OS, and whether the target runtime is native or WSL/Linux.

## whichllm Pass

Use `whichllm` first for recommendations and planning. Prefer `uvx` for one-off runs:

```bash
uvx whichllm@latest --status
uvx whichllm@latest --gpu "RTX 3090" --top 10 --status
uvx whichllm@latest --gpu "RTX 3090" --top 10 --json
uvx whichllm@latest plan "llama 3 70b"
uvx whichllm@latest upgrade "RTX 4090" "RTX 5090" "H100"
```

Interpret the result:

- `full_gpu`: good daily-driver candidate.
- `partial_offload`: runnable but slower; recommend only when quality matters more than latency.
- `cpu_only`: fallback, not a good interactive default unless the model is small.
- `Q4_K_M`: default fit/quality compromise.
- `Q5_K_M` or `Q6_K`: prefer when VRAM allows.
- `Q8_0`: use only when VRAM headroom is large or quantization loss must be minimized.

For 24GB NVIDIA cards, expect the practical sweet spot to be 14B-32B GGUF at Q4-Q6. Treat 70B as "can run with offload" rather than the default recommendation unless the user explicitly wants maximum quality.

## Runtime Plan

Choose runtime by user goal:

- **Beginner / Windows desktop**: LM Studio. Recommend GGUF, CUDA acceleration, all GPU layers when it fits, and model storage on a large non-system drive.
- **CLI / API server**: Ollama or llama.cpp server.
- **Repeatable benchmarking**: llama.cpp with fixed prompt/gen/trial counts.
- **Python experimentation**: `whichllm snippet` or explicit `llama-cpp-python` snippets.

Always account for disk. Large GGUFs can consume 5-50GB each; avoid putting model caches on a nearly full system drive.

## whatcanirun Pass

Use `whatcanirun` after a candidate has been selected and the user wants real benchmark data. It is not just a recommendation tool.

Important platform constraint: the CLI's device detection supports macOS arm64 and Linux x64. Do not promise native Windows support. On Windows, use WSL2/Linux with NVIDIA CUDA access or choose a different benchmark path.

Typical commands:

```bash
bunx whatcanirun@latest show device
bunx whatcanirun@latest show runtime llama.cpp
bunx whatcanirun@latest run --model ORG/REPO:file.gguf --runtime llama.cpp --prompt-tokens 4096 --gen-tokens 1024 --trials 5
bunx whatcanirun@latest run --model ORG/REPO:file.gguf --runtime llama.cpp --prompt-tokens 4096 --gen-tokens 1024 --trials 5 --submit
```

Use `--submit` only when the user wants to upload the run. Without `--submit`, keep the bundle local and report path, TTFT, prefill TPS, decode TPS, and memory.

## Answer Shape

When advising a user, include:

- Hardware summary.
- Best daily-driver model and quantization.
- One or two alternatives by goal: faster, higher quality, coding, long context.
- Runtime recommendation.
- Exact commands or UI steps.
- Benchmark validation path.
- Known limits and tradeoffs.

Keep the recommendation decisive. Do not dump a long leaderboard unless the user asks for comparison.

## References

For command recipes and interpretation notes, read `references/command-recipes.md` when exact commands are needed.
