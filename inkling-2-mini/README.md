# Vast.ai template: Inkling 2 Mini on llama.cpp (one 24 GB GPU)

**[Open the Inkling 2 Mini template on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=a774aa819ddc58c0c3ff05d2fac9c11d)**: the console opens with it selected; pick a GPU and rent. Our referral link (code `623346`): you pay Vast's normal price and get no bonus; we earn 3% of what you spend ([terms](https://docs.vast.ai/guides/reference/referral-program)).

Settings read from Vast's template API, November 27, 2026 (Vast template 811843):

| Setting | Value |
|---|---|
| Image | `ghcr.io/ggml-org/llama.cpp:server-cuda-b12602`, the official llama.cpp server image ([GitHub packages](https://github.com/ggml-org/llama.cpp/pkgs/container/llama.cpp)) |
| What it serves | Inkling 2 Mini (Thinking Machines), IQ4_NL quantization, 32K context, OpenAI-compatible API and llama.cpp's chat UI |
| GPU filter | one GPU, 22 GB+ VRAM, CUDA 12.8+, x86-64 host, 200 Mbps+ download |
| Default disk | 40 GB |
| Port | 8080 (API and chat UI) |
| API key | `LLAMA_API_KEY` |

> **Change the API key before you rent.** The template ships with `LLAMA_API_KEY=CHANGE-ME-to-your-own-long-random-key`. Set your own long random value in the template's environment, or anyone who finds the port can use your server.

## Steps

1. Open the template link above, edit the environment to set your own `LLAMA_API_KEY`.
2. Pick a 24 GB card (RTX 3090, RTX 4090 or similar); live prices: [Vast.ai GPU prices today](https://aliteq.com/vast-ai-pricing).
3. Rent and wait for the model download on first boot (the cache is kept in `/workspace/llama-cache`).
4. Open port 8080 for the chat UI, or point any OpenAI-compatible client at it with your key.
5. **Destroy** the instance when done; a stopped instance still pays for storage.

## Related

- [Can you run Inkling 2 Mini locally?](https://aliteq.com/can-you-run-inkling-2-mini-locally)
- [What Inkling 2 Mini costs to run](https://aliteq.com/cost-to-run/inkling-2-mini)
- [All templates in this repo](../)
