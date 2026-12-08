# Diffusion Models: From Prompts to Images and Video – Labs

Hands-on labs for the AMD AI Academy course *Diffusion Models: From Prompts to Images and Video*.

| Notebook | What you do |
|---|---|
| [`diffusion-models_image-generation-lab.ipynb`](diffusion-models_image-generation-lab.ipynb) | Generate images from text with 🤗 Diffusers and [Qwen-Image](https://huggingface.co/Qwen/Qwen-Image) |
| [`diffusion-models_video-generation-lab.ipynb`](diffusion-models_video-generation-lab.ipynb) | Generate video from text (or text and an image) with [ComfyUI](https://github.com/comfyanonymous/ComfyUI) and Wan 2.2 TI2V 5B |

## Tested environment

Both labs were run end to end on December 8, 2026 with this setup:

- **GPU:** 1× AMD Instinct MI300X.
- **Docker image:** `vllm/vllm-openai-rocm:v0.26.0` (PyTorch 2.11, ROCm 7.2), with Jupyter installed on top.

Results:

| Lab | Setup and model download | Generation |
|---|---|---|
| Image | ~1.5 min | 1664×928 image in ~28 s |
| Video | ~1.5 min | 5-second 1280×704 video (121 frames) in ~100 s |

Model download time depends on your network speed.

## Requirements

- About 58 GB of disk space for the Qwen-Image weights and about 18 GB for the Wan 2.2 models.
- The video lab's *Open the ComfyUI Interface* section assumes the AMD AI Academy notebook proxy (notebooks.amd.com). On another machine, adjust the `--listen` and `--comfy-api-base` options in the server cell, or forward port 8000 over SSH.
