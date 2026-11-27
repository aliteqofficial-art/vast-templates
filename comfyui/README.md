# Vast.ai ComfyUI template (Flux, SDXL, Wan 2.2 ready)

**[Open the ComfyUI template on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=0ab5fb6b65703a1865fef450b2a61d14)**: the console opens with it selected; pick a GPU and rent. Our referral link (code `623346`): you pay Vast's normal price and get no bonus; we earn 3% of what you spend ([terms](https://docs.vast.ai/guides/reference/referral-program)).

Settings read from Vast's template API, November 27, 2026 (Vast template 805903):

| Setting | Value |
|---|---|
| Image | `vastai/comfy:v0.43.0-cuda-13.2-py312`, Vast's own maintained ComfyUI image ([Docker Hub](https://hub.docker.com/r/vastai/comfy/)) |
| Launch mode | Jupyter, with SSH on |
| Vast filter | `cuda_max_good` ≥ 13.2, `compute_cap` ≥ 800 (RTX 30-series, A100 and newer), CPU amd64 or arm64. No VRAM minimum, so 8–12 GB cards are listed too |
| We recommend | 24 GB for SDXL and Flux fp8, 48 GB for Wan 2.2 14B at higher resolutions (table below). The filter doesn't enforce this: filter by VRAM in the console yourself |
| Default disk | 32 GB (raise it before renting: model files are large and the disk can't be resized later) |
| ComfyUI | runs behind Vast's Instance Portal (internal port 18188), started with `--disable-auto-launch --enable-cors-header` |
| Starter workflow | the SDXL Turbo example from Comfy-Org's workflow templates, preloaded |
| Ports | 1111 (Instance Portal), 8188 (ComfyUI), 8080 (Jupyter), 8384 (Syncthing) and Vast's portal service ports |

## Which GPU for which workflow

| Workflow | Card that fits |
|---|---|
| SDXL, Flux (fp8) | 24 GB: RTX 3090 or RTX 4090 |
| Wan 2.2 14B video, higher resolutions | 48 GB: RTX A6000, L40S, RTX 6000 Ada |
| Quick tests, SD 1.5 | 12–16 GB is enough (the template's filter starts at RTX 30-series, compute capability 8.0) |

Live hourly price for each card: [Vast.ai GPU prices today](https://aliteq.com/vast-ai-pricing). Cheapest card per ComfyUI workflow, with per-clip cost for Wan 2.2: [cloud GPU for ComfyUI and Stable Diffusion](https://aliteq.com/cloud-gpu-for-comfyui-stable-diffusion).

## Steps

1. Open the template link above and filter for your card (24 GB or 48 GB).
2. Set the disk to fit your models (Flux and Wan 2.2 14B files run to tens of gigabytes).
3. Rent, then click **Open** on the instance: the Instance Portal links ComfyUI, Jupyter and the terminal.
4. Download the models you need into ComfyUI's models folders (ComfyUI-Manager, or `wget` from the Jupyter terminal).
5. Copy your outputs off and **destroy** the instance when done; a stopped instance still pays for storage.

## Related

- [Vast's own ComfyUI guide](https://vast.ai/article/getting-started-with-comfy-UI)
- [All templates in this repo](../)
- [Is Vast.ai safe and worth it?](https://aliteq.com/vast-ai-review)
