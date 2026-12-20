# Qwencensored

> **Un**filtered. **Un**restricted. **Qwen**censored.

Welcome to **Qwencensored** — a centralized repository and release hub for abliterated, fine-tuned, and uncensored variants of the Qwen family models.

- Project page: https://bAN0NYM0US.github.io/Qwencensored/
- Repository: https://github.com/bAN0NYM0US/Qwencensored
- Models: https://huggingface.co/benANONYMOUS

## How the releases work

There are four releases for each model, using two main aspects: **3** and **5**.

- **IQ3_XXS (3-bit hybrid):** quantized using a custom `IQ3_XXS` recipe with **Q5 critical layers preserved** — the memory footprint of a Q3 quant while retaining the reasoning, coherence, and intelligence of a standard Q4 release. See [[Quantization]].
- **IQ5_XXS (5-bit):** Q5 through all layers.

**GGUF 3/5 is for everything; MLX 3/5 is for Apple.**

## Wiki pages

- [[Models]] — the model directory (with download links) and the model breakdown.
- [[Quantization]] — about the `IQ3_XXS` (Q5 critical layers) quantization.
- [[Quickstart]] — running a model locally with llama.cpp.

## Models at a glance

| Model | Architecture | Modality |
| :--- | :--- | :--- |
| **Qwen Image 2.1 Turbo** | Qwen-Image 2.1, 8B | Image generation |
| **Wan2.2 TI2V** | Wan 2.2, 17B | Video generation |
| **Qwen 3.8 Flash Next** | Qwen 3.8, 177B | Coding |
| **Qwen 4 56B A3B** | Qwen 4, 57B | Agentic |
| **Qwopus 3.5 9B** | Qwen 3.5 | Language & reasoning |
| **Qwopus 3.8 27B** | Qwen 3.8 | Language & reasoning |

Full detail, VRAM estimates, and Hugging Face links: [[Models]].

*Qwencensored is an independent project and is not affiliated with Alibaba, the Qwen team, or Hugging Face. Base models remain subject to their upstream licenses — see each model's Hugging Face page.*
