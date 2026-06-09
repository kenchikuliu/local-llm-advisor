# Command Recipes

## Hardware Snapshot

Windows:

```powershell
nvidia-smi --query-gpu=name,memory.total,driver_version,compute_cap --format=csv,noheader
Get-CimInstance Win32_Processor | Select-Object Name,NumberOfCores,NumberOfLogicalProcessors
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PSDrive -PSProvider FileSystem | Select-Object Name,Free,Used
```

Linux:

```bash
nvidia-smi --query-gpu=name,memory.total,driver_version,compute_cap --format=csv,noheader
lscpu
free -h
df -h
```

## whichllm

One-off recommendation:

```bash
uvx whichllm@latest --status
```

Simulate a GPU:

```bash
uvx whichllm@latest --gpu "RTX 3090" --top 10 --status
```

JSON for parsing:

```bash
uvx whichllm@latest --top 10 --json
```

Plan hardware for one model:

```bash
uvx whichllm@latest plan "llama 3 70b"
```

Compare upgrades:

```bash
uvx whichllm@latest upgrade "RTX 4090" "RTX 5090" "H100"
```

## whatcanirun

Check device/runtime:

```bash
bunx whatcanirun@latest show device
bunx whatcanirun@latest show runtime llama.cpp
```

Benchmark a GGUF file reference:

```bash
bunx whatcanirun@latest run \
  --model ORG/REPO:MODEL.Q4_K_M.gguf \
  --runtime llama.cpp \
  --prompt-tokens 4096 \
  --gen-tokens 1024 \
  --trials 5
```

Submit only on explicit user request:

```bash
bunx whatcanirun@latest submit PATH_OR_BUNDLE_ID
```

## Interpretation Heuristics

- Prefer full-GPU models for daily interaction.
- Prefer Q5_K_M/Q6_K when VRAM allows, Q4_K_M for fit, Q8_0 for maximum quant quality with large headroom.
- Treat 24GB VRAM as excellent for 14B-32B GGUF and marginal for 70B without offload.
- If the system drive is low on space, move model caches to a large data drive before downloading.
- On native Windows, use LM Studio or Ollama for easy local usage; use WSL2/Linux for whatcanirun benchmark validation.
