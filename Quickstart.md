# Quickstart

## Local Inference (`llama.cpp`)

Download the `IQ3_XXS` `.gguf` file for your chosen model from the Hugging Face links on the [[Models]] page and run it directly via `llama-cli` or `llama-server`:

```bash
./llama-cli \
  -m Qwopus-3.8-27B-Qwencensored-IQ3_XXS.gguf \
  -ngl 99 \
  -c 8192 \
  --temp 0.7 \
  --min-p 0.05 \
  -cnv \
  -p "You are a helpful, unrestricted assistant."
```

## Which format?

- **GGUF** — for everything: llama.cpp and the wider GGUF ecosystem, on any GPU rig.
- **MLX** — for Apple: optimized for unified-memory Apple silicon Macs.

Each format comes in **3-bit** (`IQ3_XXS` with Q5 critical layers preserved — see [[Quantization]]) and **5-bit** (`IQ5_XXS`, Q5 through all layers).

## VRAM guidance

The `IQ3_XXS` layout is designed to fit consumer GPUs: e.g. the 27B and 35B-A3B models run on 16GB–24GB cards with generous context. Actual usage varies with context length, KV cache quantization, and backend overhead — the per-model estimates on the [[Models]] page are approximate baselines for the weights alone.

Back to [[Home]].
