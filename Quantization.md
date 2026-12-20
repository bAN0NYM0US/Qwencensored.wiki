# About the `IQ3_XXS` (Q5 Critical Layers) Quantization

Standard 3-bit quantizations often suffer from noticeable perplexity degradation and coherence loss during complex reasoning or creative tasks. To solve this without bloating file sizes, all **Qwencensored** GGUFs use a mixed-precision `IQ3_XXS` layout:

- **Base Weights (`IQ3_XXS`):** Keeps the overall disk footprint and VRAM requirement compact, fitting comfortably on consumer GPUs (e.g., running the 27B and 35B-A3B models on 16GB–24GB cards with generous context).
- **Critical Layers Preserved (`Q5_K` / `Q5_0`):** Sensitive tensors — including attention projections (`attn_v`, `attn_output`), token embeddings, and output heads — are held at 5-bit precision.
- **The Result:** Roughly Q4-level intelligence, instruction adherence, and prose quality packed into a Q3 memory footprint.

## The four releases per model

Every model ships in two bit-widths, each in both formats:

| | GGUF (everything) | MLX (Apple) |
| :--- | :--- | :--- |
| **IQ3_XXS — 3-bit hybrid** | Q3 footprint, Q5 critical layers | Q3 footprint, Q5 critical layers |
| **IQ5_XXS — 5-bit** | Q5 through all layers | Q5 through all layers |

Choose `IQ3_XXS` when VRAM is tight and you want Q4-class quality anyway; choose `IQ5_XXS` when you have the memory and want full 5-bit everywhere. Model list and download links: [[Models]]. Running a model: [[Quickstart]].

Back to [[Home]].
