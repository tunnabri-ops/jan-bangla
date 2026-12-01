# 🤖 jan-bangla

[![Offline AI](https://img.shields.io/badge/type-offline%20ai%20chat-blue)](https://github.com/tunnabri-ops/jan-bangla)
[![Language](https://img.shields.io/badge/UI-Bangla-orange)](https://github.com/tunnabri-ops/jan-bangla)

**Offline Bangla AI chat with local models — no cloud, no key, your chats stay on your machine.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- **Small-model presets** in `models.json` (for low-end phones and PCs):
  - Qwen2.5 3B Q4_K_M — ~2 GB, Bangla chat, fast on 8 GB RAM
  - Qwen2.5 7B Q4_K_M — ~4.7 GB, better Bangla, needs 8 GB+ RAM
  - Qwen3 4B Q4_K_M — ~2.6 GB, newer, good Bangla reasoning
- **Local server** — `http://localhost:1337`, OpenAI-compatible
- **Bangla system prompt** in `bangla-prompts.md` — answers always in clear Bangla, short sentences, with examples

## 🚀 How to use

1. Download a model from the app's model hub (see the preset list in `models.json`).
2. Set the Bangla system prompt from `bangla-prompts.md`.
3. Chat offline — the model runs on your own machine.

## ⚠️ Honest limits

- **8 GB RAM minimum** for the desktop app.
- The app is desktop-only today — a mobile PWA / lightweight web UI is still to come.
- A one-click preset downloader for the 3–4B models is still to come.

## 🇧🇩 বাংলা

**জান বাংলা — ইন্টারনেট ছাড়াই বাংলায় AI চ্যাট।**

- ছোট মডেল (Qwen2.5 / Qwen3 3–4B) নামিয়ে নিজের কম্পিউটারে চালান
- `bangla-prompts.md`-এর বাংলা সিস্টেম প্রম্পট ব্যবহার করুন — উত্তর সবসময় পরিষ্কার বাংলায় আসবে

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like; credit is appreciated.
