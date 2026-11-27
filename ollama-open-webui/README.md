# Vast.ai Ollama + Open WebUI template (private ChatGPT-style chat)

**[Open the Ollama + Open WebUI template on Vast](https://cloud.vast.ai/?ref_id=623346&template_id=26e7446a7d6906ee366b620c84e1e422)**: the console opens with it selected; pick a GPU and rent. Our referral link (code `623346`): you pay Vast's normal price and get no bonus; we earn 3% of what you spend ([terms](https://docs.vast.ai/guides/reference/referral-program)).

Settings read from Vast's template API, November 27, 2026 (Vast template 817922):

| Setting | Value |
|---|---|
| Image | `vastai/openwebui:v0.12.4`, Vast's own maintained Open WebUI image ([Docker Hub](https://hub.docker.com/r/vastai/openwebui/)) |
| Launch mode | Jupyter, with SSH on |
| Vast filter | `gpu_ram` ≥ 22000 MB per GPU, `cuda_max_good` ≥ 12.8, CPU amd64 or arm64: lists single 24 GB cards like the RTX 3090 and RTX 4090 and up |
| Default model setting | `OLLAMA_MODEL="qwen3.5:35b"` (change it in the template's environment before renting) |
| Default disk | 50 GB |
| Apps in the Instance Portal | Open WebUI (port 7500), Ollama API (port 11434), Jupyter and terminal (8080), Syncthing (8384) |

## Pick the GPU by model size

**This template lists machines where every GPU has 22 GB+ of VRAM**: single 24 GB cards like the RTX 3090 and RTX 4090, and up (RTX 5090, 48 GB cards such as the RTX A6000 and L40S, and multi-GPU machines with cards like these). Cards with less than 22 GB (8–16 GB) don't show up in its search.

A model has to fit in VRAM with room for its context. The default `qwen3.5:35b` is a 22 GB download (Q4_K_M weights plus its vision projector, per [Ollama's library](https://ollama.com/library/qwen3.5)), and it fits a 24 GB card, but tightly: our calculator puts Qwen3.5 35B-A3B at Q4_K_M at about 21.2 GB with an 8K context ([cost to run Qwen3.5 35B-A3B](https://aliteq.com/cost-to-run/qwen3.5-35b-a3b)). Bigger contexts need more VRAM, so if you raise the context length, check the calculator first or pick a bigger card. 4-bit 70B models need 48 GB+. For any specific model, our calculator shows what fits and the cheapest card that runs it: [cost to run a model](https://aliteq.com/cost-to-run). Live hourly prices: [Vast.ai GPU prices today](https://aliteq.com/vast-ai-pricing).

## Steps

1. Open the template link above and pick a card that fits your model.
2. Rent, then click **Open**: the Instance Portal links Open WebUI and the Ollama API.
3. In Open WebUI, create your admin account, then pull a model (or keep the default).
4. Use Ollama's API on port 11434 from your own apps if you need it.
5. **Destroy** the instance when done; a stopped instance still pays for storage.

## Related

- [How to run a local LLM: Ollama, LM Studio and more](https://aliteq.com/how-to-run-a-local-llm-on-your-pc-beginners-guide)
- [All templates in this repo](../)
