<p align="center">
  <a href="https://github.com/Yamz-Labs/kyojin">
    <img src="https://raw.githubusercontent.com/Yamz-Labs/.github/main/profile/yamz-banner.png" alt="Kyojin V2: big open models on Apple Silicon, NVIDIA and AMD Strix Halo" width="100%">
  </a>
</p>

# Yamz Labs

We build open-source local AI inference software and calibrated model packs to run big open models on a single desktop machine: **Apple Silicon (MLX)**, **NVIDIA (CUDA)** and **AMD Strix Halo (ROCm)**. Every speed and quality number we publish has a date and a protocol; what we did not measure, we say so.

## Kyojin V2

**[Kyojin](https://github.com/Yamz-Labs/kyojin)** is our free, MIT block-graph engine shared across Mac, NVIDIA and AMD. One server, one scheduler, one prefix cache and one speculative drafting system, with OpenAI and Anthropic APIs, continuous batching, tool calling, reasoning and vision.

```bash
curl -fsSL https://raw.githubusercontent.com/Yamz-Labs/kyojin/main/install.sh | sh
kyojin launch
```

Tested V2 flagship models include **Mistral 5 Nano**, **Muse Glimmer 1.5**, **DeepSeek V4.1 Flash** and **Hy4.1 Flash** (plus Qwen4 35B, Qwen3.8 27B, Qwen3.8 Flash-Next and GLM-5.3 Flash).

**See them in action:** [Explore 20 interactive 3D worlds](https://yamzlabs.com/worlds/) built in three.js from five prompts by our four flagship local models running on Kyojin V2.

## Model packs on Hugging Face

Calibrated EXL3 packs published under **[huggingface.co/yamz-labs](https://huggingface.co/yamz-labs)**, verified against the official weights:

**Kyojin V2 & 1.x compatible**
- [Qwen3.8-Flash-Next-EXL3-Yamz](https://huggingface.co/yamz-labs/Qwen3.8-Flash-Next-EXL3-Yamz) (V2 & 1.x on Strix Halo 128 GB)
- [GLM-5.3-Flash-EXL3-Yamz](https://huggingface.co/yamz-labs/GLM-5.3-Flash-EXL3-Yamz) (V2 & 1.x on Strix Halo 128 GB) · [Uncensored](https://huggingface.co/yamz-labs/GLM-5.3-Flash-EXL3-Yamz-Uncensored) (not tested on V2 yet)

**Kyojin 1.x archive**
- [DeepSeek-V4.1-Flash-EXL3-Yamz](https://huggingface.co/yamz-labs/DeepSeek-V4.1-Flash-EXL3-Yamz) (1.x SSD mode on Strix Halo 128 GB)
- [MiMo-V2.6-Flash-MOPD-EXL3-Yamz](https://huggingface.co/yamz-labs/MiMo-V2.6-Flash-MOPD-EXL3-Yamz) · [Uncensored](https://huggingface.co/yamz-labs/MiMo-V2.6-Flash-MOPD-EXL3-Yamz-Uncensored)
- [Flint-40B-A2.5B-EXL3-Yamz](https://huggingface.co/yamz-labs/Flint-40B-A2.5B-EXL3-Yamz)
- [Nanbeige4.3-33B-EXL3-Yamz](https://huggingface.co/yamz-labs/Nanbeige4.3-33B-EXL3-Yamz)

## Links

- **Engine:** [github.com/Yamz-Labs/kyojin](https://github.com/Yamz-Labs/kyojin)
- **Interactive 3D worlds:** [yamzlabs.com/worlds](https://yamzlabs.com/worlds/)
- **Website:** [yamzlabs.com](https://yamzlabs.com)
- **News:** [@YamzLabs on X](https://x.com/YamzLabs)

<sub>Not affiliated with Z.ai, Alibaba, Xiaomi, DeepSeek, Tencent, Mistral, turboderp, AMD, NVIDIA or Apple.</sub>
