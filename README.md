# One-click Vast.ai templates for ComfyUI, Ollama + Open WebUI and llama.cpp

Ready-made, public [Vast.ai](https://vast.ai) templates published by [Aliteq](https://aliteq.com). Click a link, pick a GPU, rent: the Docker image, ports, start script and web UI are already set up, so you skip installing drivers and apps. Every detail below is read from Vast's template API (checked November 27, 2026); the same data is in [`templates.json`](templates.json).

> **Referral disclosure:** every "Open on Vast" link here is our Vast referral link (code **`623346`**, `https://cloud.vast.ai/?ref_id=623346`). Vast counts a public template link as a referral. You pay Vast's normal prices and get no sign-up bonus from it; Aliteq earns 3% of what you spend ([Vast's referral program](https://docs.vast.ai/guides/reference/referral-program)). Vast publishes no public promo code.

## The templates

| Template | Use it for | Image | Vast filter (exact, from the template API) | We recommend | Open |
|---|---|---|---|---|---|
| [**ComfyUI (Flux, SDXL, Wan ready)**](comfyui/) | Image and video generation: Flux, SDXL, Wan 2.2 workflows | `vastai/comfy:v0.43.0-cuda-13.2-py312` (Vast's own ComfyUI image) | `cuda_max_good` ≥ 13.2, `compute_cap` ≥ 800 (RTX 30-series, A100 and newer), CPU amd64 or arm64. **No VRAM minimum**: 8–12 GB cards are listed too | 24 GB (RTX 3090, RTX 4090) for SDXL and Flux fp8; 48 GB (RTX A6000, L40S) for Wan 2.2 14B at higher resolutions | [Open on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=0ab5fb6b65703a1865fef450b2a61d14) |
| [**Ollama + Open WebUI**](ollama-open-webui/) | A private ChatGPT-style chat on open models (default `qwen3.5:35b`) | `vastai/openwebui:v0.12.4` (Vast's own Open WebUI image) | `gpu_ram` ≥ 16000 MB per GPU and `gpu_total_ram` ≥ 32000 MB, `cuda_max_good` ≥ 12.8, CPU amd64 or arm64. So it lists only machines with 32 GB+ VRAM in total, such as one RTX 5090 or 2× 16 GB cards; single 8–24 GB cards (RTX 3090 and RTX 4090 included) don't show up | The default `qwen3.5:35b` (22 GB download) fits every machine it lists; 4-bit 70B models need 48 GB+ | [Open on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=a4ad53d45822d9e13c52499f9ab50e58) |
| [**Inkling 2 Mini on llama.cpp**](inkling-2-mini/) | An OpenAI-compatible API + chat UI for Inkling 2 Mini (IQ4_NL, 32K context) | `ghcr.io/ggml-org/llama.cpp:server-cuda-b12602` | `num_gpus` = 1, `gpu_ram` ≥ 22000 MB, `cuda_max_good` ≥ 12.8, `compute_cap` ≥ 750, CPU amd64, `inet_down` ≥ 200 Mbps | one 24 GB card (RTX 3090, RTX 4090) | [Open on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=a774aa819ddc58c0c3ff05d2fac9c11d) |

The **Vast filter** column is exactly what each template asks Vast's search for, so the console only lists machines that pass it. **We recommend** is our VRAM guidance for the workload; the filter doesn't enforce it, so pick the card yourself.

**Same-name duplicate:** Vast also lists a fourth public template with the same name, "Aliteq Ollama + Open WebUI (local LLM chat)" (template 809914, a later copy with identical settings). Every link here and on aliteq.com opens template **805904**; use those links rather than searching by name.

## Quick start (any template)

1. Click **Open on Vast**. The Vast console opens with the template selected. New to Vast? Create an account there; Vast is prepaid and the [minimum deposit is $5](https://docs.vast.ai/guides/get-started/quickstart).
2. Pick a machine. Sort by price, but check reliability (99%+ for anything over an hour) and the host's bandwidth price before you pull big models.
3. Set the disk size. The templates default to 32 to 40 GB; image and video models need more, so add room before you rent (you can't grow it later without a new instance).
4. Rent, wait for it to load, then click **Open** on the instance. ComfyUI and Ollama + Open WebUI open Vast's **Instance Portal**, which links each app.
5. **Destroy the instance when you're done.** Vast keeps billing storage while an instance is stopped ([billing docs](https://docs.vast.ai/guides/reference/faq/billing)).

## What will it cost?

Vast is a marketplace, so prices change every hour. Live "from" and "typical" prices for every GPU, read hourly from Vast's marketplace: **[Vast.ai GPU prices today](https://aliteq.com/vast-ai-pricing)** (plain-text copy: [vast-ai-pricing.md](https://aliteq.com/vast-ai-pricing.md)). Interruptible (bid) instances cost less but a higher bid can stop them; on-demand doesn't get interrupted.

## Questions

**Is there a one-click Vast.ai template for ComfyUI?**
Yes. Vast publishes its own ComfyUI template, and the [ComfyUI template here](comfyui/) uses Vast's same `vastai/comfy` image with the ports, portal and a starter workflow set.

**Is there a Vast.ai template for Ollama or Open WebUI?**
Yes, [Ollama + Open WebUI](ollama-open-webui/): chat in the browser, with Ollama's API on port 11434 for your own apps.

**Is there a Vast.ai template for Wan 2.2?**
Use the [ComfyUI template](comfyui/) and load a Wan 2.2 workflow; give it a 48 GB card and a large disk for the 14B models. Vast's docs also describe a Wan 2.2 serverless template.

**Do these templates cost anything extra?**
No. You pay Vast's hourly price for the machine you pick, plus its storage and bandwidth. The templates are free.

**Is there a Vast.ai promo code?**
Vast publishes none, and referral codes (including ours) give the new user no bonus. Details: [Vast.ai referral code](https://aliteq.com/vast-referral-code). Every GPU cloud's code and what it actually gets you: [GPU cloud referral codes](https://aliteq.com/gpu-cloud-referral-codes).

**Who maintains these?**
[Aliteq](https://aliteq.com) publishes the template settings; the ComfyUI and Open WebUI images are Vast's own maintained images, and the llama.cpp image is the official one from ggml-org. We haven't published our own benchmark runs on them.

## More

- [Cheapest cloud GPU for ComfyUI, Flux and Wan 2.2](https://aliteq.com/cloud-gpu-for-comfyui-stable-diffusion)
- [Can your GPU run a model, and what it costs to rent one that can](https://aliteq.com/cost-to-run)
- [Is Vast.ai safe and worth it?](https://aliteq.com/vast-ai-review)
- [Vast's template docs](https://docs.vast.ai/guides/templates/creating-templates)
