# Free Local AI Models for Motion Design

A free, locally-runnable AI stack for a motion designer's end-to-end workflow — no subscriptions, everything runs on your own PC.

Built for motion designers who also design social media posts, covering B2B brand films and social content:

**Idea → Story → Voice → Storyboard → Final Output**

> **Last updated: 3 December 2026 (weekly update #5).** What's new: ComfyUI 0.47.0/0.47.1 (2 Dec — w3/w5 quantization, FLUX UltraTex memory cut, ModelMergeMiniMaxH3 node); Ming-Image-0.2-Design (26 Nov, MIT, #1 open-weight image model — new design contender, needs an 80 GB GPU for now); h3-ncnn-vulkan (1 Dec — MiniMax H3 video+audio on any Vulkan GPU, no CUDA); Kandinsky ImageSR 2.0 + Video SR 2.0 (24–26 Nov, MIT upscalers); THREE new Bengali TTS candidates — Libra-TTS (19 Nov, Apache 2.0, tiny CPU model), Indic-Speak (Sep 2026, Bengali at production quality, Indic Open Model Licence — flag it), IndicF5 (Mar 2025, MIT, Bengali + zero-shot cloning — missed in earlier updates); Nemotron-Labs-Image-30B-A3B warning (24 Nov, NON-commercial licence despite "open weights" headlines); Ollama 0.40.19 (26 Nov), llama.cpp v1.1.0 (26 Nov, built-in TTS incl. Kokoro + Zonos3-Mini); Wan 3.0 / Qwen-Image-3.0 / Qwen4 still no open weights. No #1 pick changed. Previous update (26 Nov 2026): Inkling 2 Mini (20 Nov, Apache 2.0, 26.4B looped MoE, ~20 GB, 1M context) — new Stage 1 contender on Macs with 32 GB+ via Ollama, GGUF for other hardware; Ollama 0.40.18 stable (24 Nov) / LM Studio 0.4.29 (25 Nov) / Pinokio 8.4.1 (24 Nov); Kitten TTS 2 family (announced 19 Nov, Apache 2.0, ultra-light CPU TTS — tiny models have no Bengali, no cloning); indic-tiny-tts-bengali (Oct 2026, CC-BY-4.0, 22.5M, CPU) — third local Bengali TTS test candidate, untested; Qwen4-Max preview retired 25 Nov, still no open weights; pi-H3 1.0 (21 Nov) — 2/4-step MiniMax H3 video accelerator, same community licence (excludes US/EU/UK/South Korea); MOSS-Image 4-step LoRA (19 Nov, Apache 2.0, ~14× faster); ComfyUI 0.46.0 drops DirectML — AMD/Intel-GPU Windows users should stay on 0.45.x or earlier.

## 🌐 The Guide

Open **`index.html`** in this repo for the full interactive guide — including RAM (8/16/32/64 GB) and VRAM (8/12/16/24 GB) tier selectors that show exactly which models will run on your hardware.

The full market research behind the guide is in **[RESEARCH.md](RESEARCH.md)**.

## The $0 Local Stack

**Install order:** Pinokio (1-click installer) → LM Studio (for LLMs) → ComfyUI (for image & video)

| Stage | #1 Free Local Pick | Licence | Hardware |
|---|---|---|---|
| 1. Content idea + Story / Script | **Qwen3-14B** (LM Studio / Ollama); 24 GB step-up: **Qwen3.8-27B**; 24 GB alternatives: **Muse Glimmer 30B** (best permissive creative-writing score), **Qwen3.6-35B-A3B** (fastest MoE); Mac 32 GB+ alternative: **Inkling 2 Mini** (NEW 20 Nov, Apache 2.0) | Apache 2.0 ✅ commercial | 12–16 GB VRAM (Q4); Qwen3-8B for 5–6 GB; Qwen3.8-27B / Glimmer 30B / Qwen3.6-35B-A3B need 24 GB; Inkling 2 Mini ~20 GB on 32 GB+ Macs |
| 2. Voice generation (TTS) | **Qwen3-TTS 1.7B** for cloning (Chatterbox retired 4 Nov 2026) · **Kokoro-82M** for draft VO · **Maya 2 Native** for Bengali (test first) · **ZONOS3-Mini** for Bengali on CPU (NEW 9 Nov, test first) · **indic-tiny-tts-bengali** for Bengali drafts on CPU (NEW test candidate, Oct 2026) · **Kitten TTS 2 mini** for ultra-light CPU scratch VO (NEW 19 Nov) · **Libra-TTS** for Bengali drafts on CPU (NEW 19 Nov, Apache 2.0, no cloning) · **Indic-Speak** for production-quality Bengali voices (NEW, Sep 2026 — licence-flagged, no cloning) · **IndicF5** for Bengali + zero-shot cloning (NEW, Mar 2025, MIT) | Apache 2.0 / MIT / CC-BY-4.0 ✅; Indic-Speak: Indic Open Model License v1.0 ⚠️ (not Apache/MIT — read before client use) | Qwen3-TTS ~8 GB VRAM; Kokoro runs on CPU; Maya 2 Native ~12 GB VRAM; ZONOS3-Mini runs on CPU; indic-tiny-tts-bengali + Kitten TTS 2 mini + Libra-TTS run on CPU; Indic-Speak ~7 GB fp16 (estimate); IndicF5 ~2–4 GB VRAM (estimate) |
| 3. Storyboard design (Image) | **Qwen-Image** (text-in-frame) + **FLUX 3 Image [klein]** (photoreal + editing) · **Z-Image Turbo** (fast) · **MiniMax H3-Image** (NEW 10 Nov, 16MP) · **MOSS-Image 4-step LoRA** (NEW 19 Nov, ~14× faster, Apache 2.0) · **Ming-Image-0.2-Design** (NEW 26 Nov, MIT, #1 open-weight image model — high-VRAM design contender, 80 GB validated) · **Kandinsky ImageSR 2.0** (NEW 24 Nov, MIT upscaler, ×1/×2/×4) | Qwen-Image / Z-Image / MOSS-Image / Ming-Image / Kandinsky SR: Apache 2.0 or MIT ✅; FLUX 3 [klein]: Kommunity licence — free commercial only under US$5M revenue; H3-Image: community licence — excludes US/EU/UK/South Korea, US$1M revenue line | Qwen-Image GGUF Q4 under 12 GB; FLUX 3 [klein] int8 on 8 GB (ComfyUI 0.41+); H3-Image pruned builds on 8–16 GB with heavy RAM offloading; Ming-Image-0.2-Design validated on one 80 GB GPU (low-VRAM path unproven); Kandinsky ImageSR 2.0 BF16 7.39 GiB, GGUF Q8_0 4.24 GB, pruned 2.7B build runs on 8 GB cards |
| 4. Final output (Video) | **Wan 2.2** (ComfyUI), finish in After Effects / Premiere Pro · **pi-H3 1.0** (NEW 21 Nov) as a 2/4-step MiniMax H3 speed option — same community licence, excludes US/EU/UK/South Korea · **h3-ncnn-vulkan** (NEW 1 Dec) as a MiniMax H3 runner on any Vulkan GPU (AMD/Intel/Apple/NVIDIA, no CUDA) — same community licence · **Kandinsky VSR 2.0** (NEW 26 Nov, MIT) as a video-upscaler option alongside RelayVSR | Apache 2.0 ✅ (Wan 2.2); pi-H3 / h3-ncnn-vulkan inherit the MiniMax H3 community licence ⚠️; Kandinsky VSR 2.0 MIT ✅ | TI2V-5B ~8 GB with offload; A14B FP8 on 24 GB; pi-H3 ~24–32 GB; h3-ncnn-vulkan planning budgets from ~1.4 GB VRAM for small 640×352 clips (but ~128 GB model download) |
| 5. Social media posts | **Figma** template system + ComfyUI images | — | Bangla type set as real text in Figma/Photoshop |

**Hardware sweet spot:** 24 GB NVIDIA GPU (RTX 3090 / 4090) + 32–64 GB RAM runs every #1 pick above. An 8 GB card still runs Qwen3-8B, Kokoro/Piper, FLUX 3 [klein] int8 / FLUX schnell / SDXL / Qwen-Image GGUF, and Wan 2.2 TI2V-5B (offloaded, slower).

## ⚠️ Read This Before Client Work

**Licence traps — \"free\" but NOT commercial:**
- **F5-TTS** weights — CC-BY-NC-4.0 (code is MIT, weights are not)
- **XTTS-v2** — Coqui Public Model Licence; Coqui shut down in Jan 2024, licence cannot be bought
- **Fish Speech / Fish Audio S1 / S2** open weights — CC-BY-NC-SA-4.0 (commercial use = paid Fish Audio API)
- **Fish Audio Drama 3** — Fish Audio Community License: free commercial only below US$500,000 annual revenue; no hosted service without a separate licence
- **FLUX.1 [dev]** weights — non-commercial (use FLUX.1 [schnell] for client work)
- **Qwen-Image-2.1** — Qwen Research License, NON-commercial (use Qwen-Image 20B / Qwen-Image-2512 for client work)
- **FLUX 3 Image [klein]** — Kommunity License: free commercial use only under US$5M annual revenue
- **Qwen3.8-Max / Qwen3.8-Flash-Next** — custom Qwen licences, not Apache 2.0 (only Qwen3.8-27B is Apache 2.0)
- **FLUX.2 [klein] 9B / FLUX.2 [dev]** — non-commercial (only the 4B klein is Apache 2.0)
- **MiniMax H3-Image / H3 video (and pi-H3, h3-ncnn-vulkan)** — MiniMax Community License: no rights in the US, EU, UK or South Korea (Bangladesh is covered); written authorisation above US$1M annual revenue for H3-Image, US$20M for H3 video; pi-H3 and h3-ncnn-vulkan inherit the same licence
- **NVIDIA Nemotron-Labs-Image-30B-A3B** — NVIDIA License: NON-commercial, research/evaluation only (Section 3.3, derivatives included) — do NOT use for client work despite "open weights" headlines
- **Indic-Speak** — Indic Open Model License v1.0 (NOT Apache/MIT): attribution "Built with Indic-Speak from Bodhan AI / AI4Bharat" required, derivatives under the same licence, written sign-off before offering it as an API to others; above 500M monthly users or $250M revenue needs a separate deal

**Retired, not re-licensed:** **Chatterbox** (Resemble AI) — MIT licence unchanged, but retired 4 Nov 2026: unmaintained archive, no fixes coming. Qwen3-TTS 1.7B is the maintained cloning pick now; keep Chatterbox only if it is already installed, and pin the code.

**Bengali (Bangla) reality check:** There are now SIX local Bengali TTS candidates — **Maya 2 Native** (25 Oct 2026, Apache 2.0): Bengali among 12 languages, 20 voices, voice cloning from 3–10 s, needs ~12 GB VRAM; **ZONOS3-Mini** (9 Nov 2026, Apache 2.0): Bengali among 43 languages, voice cloning, runs on CPU with no GPU needed; **indic-tiny-tts-bengali** (Oct 2026, CC-BY-4.0): tiny 22.5M CPU model, Bengali script only, 2 voices, 2.1% CER on FLORES-200 — a draft/timing candidate, not a final-VO model; **Libra-TTS** (19 Nov 2026, Apache 2.0): Bengali among 16 languages, 0.3B, 8 fixed voices, no cloning, runs on CPU — the new best Bengali DRAFT option, but Bengali quality is unmeasured; **Indic-Speak** (Sep 2026, Indic Open Model License v1.0 — flag it): Bengali at production quality among 22 Indian languages + English, 2 Bengali voices (Ishita, Sourav), 45 voices total, no cloning, needs Transformers v5; **IndicF5** (11 Mar 2025, MIT): Bengali among 11 languages, zero-shot cloning from a reference clip + transcript, ~1.4 GB weights — the only MIT Bengali option with cloning besides Maya/ZONOS. **Test all six on a real Bangla script before using any for final client VO** — final quality is not hands-on verified yet for any of them, and no model card says whether its Bengali is bn-BD or bn-IN dialect. Piper `bn_BD-google-medium` stays only as the CPU fallback for timing/drafts. Local LLMs: Qwen3.8-27B is the new 24 GB step-up; the Qwen family still has the best local Bangla, but Qwen3.8's Bengali is not separately benchmarked — verify on your own scripts.

**Dead / changed (2025–26):** Play.ht shut down 31 Dec 2025 · Sora app/API discontinued 2026 · **Chatterbox retired 4 Nov 2026** (Resemble AI left voice AI; MIT archive, unmaintained) · **OpenAI TTS API models retire 6 Jan 2027 — do not build on them** · **Fish Audio S1 retires 31 Dec 2026** (hosted; requests then served by s2.1-pro) · **Wan 2.5 / 2.6 / 2.7 / 3.0 are API-only — Wan 2.2 remains the latest Wan you can run locally** (re-verified 3 Dec 2026) · **Qwen-Image-3.0 still has no open weights** (checked 3 Dec 2026) · **Qwen4-Max generally available 16 Nov 2026** (API-only, still no open weights; the hosted preview retired 25 Nov) · **Gemini TTS preview retirement moved 17 Nov → 18 Dec 2026** · ComfyUI 0.47.0/0.47.1 (2 Dec — w3/w5 quantization, FLUX UltraTex memory cut, ModelMergeMiniMaxH3 node; ⚠️ 0.46.0 dropped DirectML support, so AMD/Intel-GPU Windows users should stay on 0.45.x or earlier) / Ollama 0.40.19 stable (26 Nov) / LM Studio 0.4.29 (25 Nov) / Pinokio 8.4.1 (24 Nov).

## Who This Is For

Motion designers, visual designers and small studios who want a repeatable, zero-subscription AI pipeline for:
- 60-second B2B product / brand films
- Social media ads and post design at volume
- Story-first workflows: VO locked before storyboard, storyboard before animation

## Licence

MIT — see [LICENSE](LICENSE). The models listed above each carry their own licences; check the table and warnings before commercial use.

---
Researched and compiled November 2026 by [Anik Hasan](https://github.com/anikr311) — Visual & Motion Designer, Dhaka, Bangladesh.
