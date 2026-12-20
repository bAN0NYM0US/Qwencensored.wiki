# Models

All downloads are on Hugging Face under [benANONYMOUS](https://huggingface.co/benANONYMOUS). Every model ships as GGUF (for everything) and MLX (for Apple), in 3-bit (`IQ3_XXS`, Q5 critical layers) and 5-bit (`IQ5_XXS`) — see [[Quantization]].

## Model directory

*File sizes below are the exact published weights scanned from Hugging Face (Dec 2026). Runtime VRAM varies with context length, KV cache quantization, and backend overhead.*

| Model Name | Base Architecture | Parameters | Modality | Quantization | Est. Size / VRAM | Downloads |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen Image 2.1 Turbo** | Qwen-Image 2.1 | 8B | Image Generation | `Q3/5` | GGUF 3.4–5.9 GB · MLX 6.7/8.4 GB | [HuggingFace](https://huggingface.co/benANONYMOUS/Qwen-Image-2.1-8B-Turbo-Uncensored-GGUF.MLX) |
| **Wan2.2 TI2V** | Wan 2.2 | 17B | Video Generation | `Q3/5` | GGUF 6.4–11.8 GB · MLX 7.6/11.6 GB | [HuggingFace](https://huggingface.co/benANONYMOUS/WAN2.2-TI2V-16B-Uncensored-GGUF.MLX) |
| **Qwen 3.8 Flash Next** | Qwen 3.8 | 177B | Coding | `Q3/5` | GGUF 88.8–127.0 GB · MLX 81.6/125.8 GB | [HuggingFace](https://huggingface.co/benANONYMOUS/Qwen3.8-Flash-Next-177B-Uncensored-GGUF.MLX) |
| **Qwen 4 56B A3B** | Qwen 4 | 57B | Agentic | `Q3/5` | GGUF 26.8–43.2 GB · MLX 25.2/39.1 GB | [HuggingFace](https://huggingface.co/benANONYMOUS/Qwen4-56B-A3B-Uncensored-GGUF.MLX) |

To run one locally, see [[Quickstart]].

## Model breakdown

### Vision & Video

- **Qwen Image 2.1:** An unrestricted multimodal vision-language and image generation model with refusal vectors removed, allowing full creative freedom for complex visual prompts.
  - HF detail: [benANONYMOUS/Qwen-Image-2.1-8B-Turbo-Uncensored-GGUF.MLX](https://huggingface.co/benANONYMOUS/Qwen-Image-2.1-8B-Turbo-Uncensored-GGUF.MLX) · 5,877 downloads · Apache-2.0 · base Qwen/Qwen3-VL-8B-Instruct text encoder (denoiser + VAE separate) · GGUF IQ3_XXS 3.37 GB · Q3_K_XL 4.32 GB · Q5_K_XL 5.88 GB · BF16 16.39 GB · MLX3 6.68 GB · MLX5 8.42 GB.
- **Wan2.2:** Uncensored weights for the Wan 2.2 video generation architecture, removing false-positive safety triggers during dynamic scene synthesis.
  - HF detail: [benANONYMOUS/WAN2.2-TI2V-16B-Uncensored-GGUF.MLX](https://huggingface.co/benANONYMOUS/WAN2.2-TI2V-16B-Uncensored-GGUF.MLX) · 4,888 downloads · Apache-2.0 · base Phr00t/WAN2.2-14B-Rapid-AllInOne · Uncensored V10, text-to-video + image-to-video (ComfyUI) · GGUF IQ3_XXS 6.41 GB · Q3_K_XL 8.66 GB · Q5_K_XL 11.75 GB · BF16 32.79 GB · MLX3 7.56 GB · MLX5 11.60 GB.

### Language & Reasoning

- **Qwopus 3.5 9B:** A lightweight, high-EQ conversational and creative writing model combining Qwen 3.5's speed with Opus-style prose and minimal alignment lecturing. *(Repo note: `Qwopus3.5.md`)*
  - HF detail: no benANONYMOUS Hugging Face release published yet — file sizes TBA.
- **Qwopus 3.8 27B:** The flagship dense creative and analytical model in the Qwopus lineup, offering deep context comprehension, nuanced roleplay, and uncensored instruction following. *(Repo note: `Qwopus3.8.md`)*
  - HF detail: no benANONYMOUS Hugging Face release published yet — file sizes TBA.
- **Qwen 3.8 Flash Next 177B:** A Mixture-of-Experts (MoE) heavyweight featuring 177B total parameters, 125B MoE, 51B Ngram, and 6B active per token — delivering smart inference speeds alongside unrestricted reasoning and coding capabilities.
  - HF detail: [benANONYMOUS/Qwen3.8-Flash-Next-177B-Uncensored-GGUF.MLX](https://huggingface.co/benANONYMOUS/Qwen3.8-Flash-Next-177B-Uncensored-GGUF.MLX) · 15,113 downloads · Qwen Community License 1.0 · base Qwen/Qwen3.8-Flash-Next · multimodal · GGUF IQ3_XXS 88.79 GB · Q3_K_XL 93.13 GB · Q5_K_XL 126.97 GB · BF16 354.03 GB · MLX3 81.61 GB · MLX5 125.83 GB.
- **Qwen 4 56B A3B:** A Mixture-of-Experts (MoE) powerhouse featuring 56B total parameters with only 3B active per token — delivering fast inference speeds alongside unrestricted reasoning and coding capabilities. *(Repo note: `Qwen4.md`)*
  - HF detail: [benANONYMOUS/Qwen4-56B-A3B-Uncensored-GGUF.MLX](https://huggingface.co/benANONYMOUS/Qwen4-56B-A3B-Uncensored-GGUF.MLX) · 6,195 downloads · Apache-2.0 · HF base_model listed as Qwen/Qwen4-35B-A3B, repo presented as the 56B A3B build · multimodal · GGUF IQ3_XXS 26.84 GB · Q3_K_XL 30.88 GB · Q5_K_XL 43.20 GB · BF16 112.81 GB · MLX3 25.22 GB · MLX5 39.09 GB.

Back to [[Home]].
