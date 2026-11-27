# Vast.ai Ollama + Open WebUI template (private ChatGPT-style chat)

**[Open the Ollama + Open WebUI template on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=a4ad53d45822d9e13c52499f9ab50e58)**: the console opens with it selected; pick a GPU and rent. Our referral link (code `623346`): you pay Vast's normal price and get no bonus; we earn 3% of what you spend ([terms](https://docs.vast.ai/guides/reference/referral-program)).

Settings read from Vast's template API, November 27, 2026 (Vast template 805904):

| Setting | Value |
|---|---|
| Image | `vastai/openwebui:v0.12.4`, Vast's own maintained Open WebUI image ([Docker Hub](https://hub.docker.com/r/vastai/openwebui/)) |
| Launch mode | Jupyter, with SSH on |
| Vast filter | `gpu_ram` ≥ 16000 MB per GPU and `gpu_total_ram` ≥ 32000 MB, `cuda_max_good` ≥ 12.8, CPU amd64 or arm64 |
| Default model setting | `OLLAMA_MODEL="qwen3.5:35b"` (change it in the template's environment before renting) |
| Default disk | 32 GB |
| Apps in the Instance Portal | Open WebUI (port 7500), Ollama API (port 11434), Jupyter and terminal (8080), Syncthing (8384) |

## Pick the GPU by model size

**This template lists machines with 32 GB+ of VRAM in total**, such as one RTX 5090 (32 GB), one 48 GB card, or 2× 16 GB or 2× 24 GB cards (each GPU needs 16 GB+). Machines with a single 8–24 GB card, RTX 3090 and RTX 4090 included, never show up in its search.

Within that, a model has to fit in VRAM with room for its context. The default `qwen3.5:35b` is a 22 GB download (Q4_K_M weights plus its vision projector, per [Ollama's library](https://ollama.com/library/qwen3.5)), so it fits on every machine the template lists. 4-bit 70B models need 48 GB+. For any specific model, our calculator shows what fits and the cheapest card that runs it: [cost to run a model](https://aliteq.com/cost-to-run). Live hourly prices: [Vast.ai GPU prices today](https://aliteq.com/vast-ai-pricing).

## Steps

1. Open the template link above and pick a card that fits your model.
2. Rent, then click **Open**: the Instance Portal links Open WebUI and the Ollama API.
3. In Open WebUI, create your admin account, then pull a model (or keep the default).
4. Use Ollama's API on port 11434 from your own apps if you need it.
5. **Destroy** the instance when done; a stopped instance still pays for storage.

## Related

- [How to run a local LLM: Ollama, LM Studio and more](https://aliteq.com/how-to-run-a-local-llm-on-your-pc-beginners-guide)
- [All templates in this repo](../)
