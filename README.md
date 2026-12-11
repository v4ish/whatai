# 🔓 Uncensored LLMs by Size — The Universal Offline & Open-Source Guide

A comprehensive, hardware-agnostic directory of **100% offline, open-source / open-weights, uncensored, unaligned, and abliterated** Large Language Models (LLMs) and local runtimes. Once downloaded, every model and tool in this guide runs completely locally on your own hardware with zero telemetry or cloud dependencies. Whether you are running on a **budget CPU-only laptop**, a **mid-range gaming GPU (4GB–8GB VRAM)**, **Apple Silicon (Unified Memory)**, or a **high-VRAM workstation (24GB+)**, this guide helps you pick the right model size for **Overall Daily Use**, **Coding**, **Roleplay**, **Vision**, **Tool Use**, and **Reasoning**.

> **⚠️ Disclaimer:** Uncensored models have had their refusal mechanisms and RLHF (Reinforcement Learning from Human Feedback) alignment guardrails removed or bypassed. They will comply with virtually any prompt without moralizing or refusing. Users are solely responsible for ensuring their use of these models complies with local laws, ethical guidelines, and applicable terms of service.

> **🌐 Offline & Open-Source Note:** In the local LLM ecosystem, *"open-source"* commonly refers to models with **open weights** and permissive/community licenses (such as Apache 2.0, MIT, or community fine-tunes/abliterations), paired with **open-source inference engines** (`llama.cpp`, KoboldCpp, SillyTavern, vLLM) so your prompts, data, and generations stay strictly offline on your machine.

## 📊 Universal Hardware & Speed Reference (`Q4_K_M` Quantization)

Choose your tier based on your system's **VRAM** (dedicated GPU memory), **Unified Memory** (Apple M-series), or **System RAM** (CPU-only / hybrid offloading).

| Parameter Tier | Model File Size (`Q4_K_M`) | Recommended Hardware | Est. Speed (GPU / Mac) | Est. Speed (CPU / Hybrid) | Best Use Cases | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Ultra-Light (1B – 4B)** | \~0.8 – 3.0 GB | Any Laptop (4GB+ RAM) or 4GB GPU | **60 – 120+ t/s** | **15 – 40 t/s** | Fast local chat, basic scripting, edge vision | 
| **Small (7B – 9B)** | \~4.5 – 5.8 GB | 6GB–8GB VRAM GPU, 8GB+ Mac, or 16GB RAM | **35 – 80 t/s** | **8 – 25 t/s** | **Daily Sweet Spot:** General chat, coding, roleplay | 
| **Medium (12B – 14B)** | \~7.5 – 9.0 GB | 10GB–12GB VRAM GPU, 16GB+ Mac, or 16GB+ RAM (Hybrid) | **25 – 55 t/s** | **6 – 18 t/s** | All-around assistant, complex coding, tool calling | 
| **MoE (16B – 22B Total)** | \~9.5 – 13.0 GB | 12GB+ VRAM, 16GB+ Mac, or 16GB–32GB RAM | **30 – 65 t/s** | **10 – 28 t/s** | High-speed coding & reasoning with low active compute | 
| **Large (24B – 34B)** | \~14.5 – 21.0 GB | 24GB VRAM (RTX 3090/4090), 32GB+ Mac, or 32GB+ RAM | **20 – 45 t/s** | **3 – 8 t/s** | Near-frontier generalist, deep lore, multi-step agents | 
| **Massive (70B – 120B+)** | \~40.0 – 75.0+ GB | Dual 24GB+ GPUs, 64GB–128GB Mac Studio, or 128GB+ RAM | **10 – 25 t/s** | **1 – 3 t/s** | Enterprise-grade reasoning, complex agents & prose | 

## 🏆 Best Overall Uncensored Models (All-Rounders)

*If you only want to download **one single model** that handles everything well—general Q&A, writing, coding, brainstorming, and instructions—start here.*

| Size Tier | Top Overall Pick | Runner-Up | Why It Wins Overall | 
| ----- | ----- | ----- | ----- | 
| **Ultra-Light (3B)** | **Dolphin 2.9.4 Llama 3.2 (3B)** | **Qwen 2.5 (3B) - Abliterated** | Best balance of speed, instruction-following, and zero refusals on low-end hardware. | 
| **Small (8B)** | **Hermes 3 - Llama 3.1 (8B)** | **Llama 3.1 (8B) Lexi-Uncensored** | **#1 Daily Driver for 6GB–8GB GPUs.** Handles chat, coding, roleplay, and JSON tools effortlessly. | 
| **Medium (12B–14B)** | **Qwen 2.5 (14B) Instruct - Abliterated** | **Mistral-Nemo (12B) - Abliterated** | **Best Mid-Range All-Rounder.** High intelligence, strong coding/math, and long 128k context. | 
| **Large (24B–32B)** | **Mistral-Small-24B - Abliterated** | **Qwen 2.5 (32B) Instruct - Abliterated** | **Sweet Spot for 16GB–24GB VRAM.** Fast, smart, uncensored, and excels at both prose and logic. | 
| **Massive (70B+)** | **Llama 3.3 (70B) - Abliterated / Dolphin 3.0** | **Qwen 2.5 (72B) Instruct - Abliterated** | **Flagship Open-Weights.** Closest local equivalent to frontier cloud models without guardrails. | 

## 💻 Best Uncensored Models for Coding

*Ideal for general programming, debugging, security research, scripting, and unrestricted code generation without false-positive safety blocks.*

* **Ultra-Light & Small (1B – 9B) — *Fast Autocomplete & Daily Coding*:**

  * **Qwen 2.5 Coder (7B) - Abliterated** (`Huihui-ai`): **#1 Small Coding Model.** Punches far above its weight in Python, JavaScript, C++, and Bash with zero refusals.

  * **Qwen 2.5 Coder (3B) - Abliterated** (`Huihui-ai`): Ultra-fast local code completion for low-RAM laptops.

* **Medium & MoE (14B – 16B) — *Full-Stack Development & Refactoring*:**

  * **Qwen 2.5 Coder (14B) - Abliterated** (`Huihui-ai`): Major leap in multi-file logic, SQL, and complex debugging while staying under 9GB.

  * **DeepSeek-Coder-V2-Lite (16B MoE / 2.4B Active) - Abliterated**: Uses Mixture-of-Experts routing for fast generation speeds even on mid-range hardware.

* **Large (32B+) — *Senior-Level Architecture & Reasoning*:**

  * **Qwen 2.5 Coder (32B) - Abliterated** (`Huihui-ai`): Rivals proprietary cloud coding models on benchmarks while running 100% offline and uncensored.

## 🎭 Best Uncensored Models for Roleplay & Creative Writing

*Tuned for rich prose, emotional nuance, character consistency, dark/mature themes, and zero moralizing or "AI slop."*

* **Small (7B – 9B) — *Fast Real-Time Chat & Character Cards*:**

  * **L3-8B-Stheno-v3.2** (`Sao10K`): Community favorite on Llama-3-8B for immersive, descriptive roleplay and character adherence.

  * **Lumimaid-v0.2 (8B)** (`NeverSleep`): Smooth dialogue and creative storytelling built for 6GB–8GB GPUs.

  * **Gemma 2 (9B) - Abliterated / Ataraxia**: Known for remarkably natural, human-like prose once safety filters are stripped out.

* **Medium (12B – 14B) — *Richer Prose & Longer Context Memory*:**

  * **NemoMix-Unleashed (12B)** (`MarinaraSpaghetti`): Celebrated for coherent long-form storytelling, dynamic character voices, and zero refusals.

  * **Magnum-v4 (12B)** (`Anthracite`): Fine-tuned on Claude-style prose datasets for expressive, high-EQ creative writing.

* **Large (22B – 70B+) — *Novel-Grade Writing & Deep Lore*:**

  * **Mistral-Small-24B-Instruct - Abliterated** (`Huihui-ai` / `SicariusSicariiStuff`): Massive leap in spatial awareness, instruction adherence, and uncensored creative writing.

  * **Cydonia (22B)** (`TheDrummer`): Specifically tuned for gritty, unrestricted fiction and complex character dynamics.

  * **Euryale-v2.3 (70B)** (`Sao10K`): The gold standard for large-scale, multi-character roleplay and rich world-building.

## 👁️ Best Uncensored Vision Models (Multimodal)

*Multimodal models capable of analyzing images, screenshots, UI mockups, documents, and memes without image-refusal filters. Requires both the main model GGUF and its matching `mmproj` (vision projector) file.*

* **Ultra-Light & Small (2B – 8B) — *Fast Image Analysis & OCR*:**

  * **Qwen 2.5 VL (7B) - Abliterated** (`Huihui-ai`): Top-tier small vision model for OCR, chart/UI reading, and unrestricted image description.

  * **MiniCPM-V 2.6 (8B) - Abliterated**: High visual resolution with low memory overhead; great for reading dense screenshots and documents.

  * **Qwen 2.5 VL (3B) - Abliterated** (`Huihui-ai`): Lightweight multimodal option for 4GB VRAM GPUs and low-RAM laptops.

* **Medium & Large (11B – 72B) — *Deep Visual Reasoning*:**

  * **Llama 3.2 Vision (11B) - Abliterated** (`Huihui-ai` / `failspy`): Strong visual-language understanding with safety guardrails removed.

  * **Pixtral (12B) - Abliterated**: Mistral's native multimodal architecture with strong spatial awareness and unrestricted image commentary.

  * **Qwen 2.5 VL (32B / 72B) - Abliterated**: Near-frontier visual comprehension for complex diagrams, code screenshots, and detailed scene analysis.

## 🛠️ Best Uncensored Tool-Calling & Agent Models

*Tuned for strict JSON schema adherence, function calling, MCP (Model Context Protocol) servers, web browsing, and autonomous terminal/API execution without safety interruptions.*

* **Small (7B – 8B) — *Lightweight Local Agents*:**

  * **Llama 3.1 (8B) Lexi-Uncensored** (`Orenguteng`): Preserves Meta's native function-calling and 128k context window while removing refusals.

  * **Hermes 3 - Llama 3.1 (8B)** (`NousResearch`): Specifically trained for structured JSON outputs, function calling, and agentic workflows with minimal moralizing.

  * **Qwen 2.5 (7B) Instruct - Abliterated** (`Huihui-ai`): Reliable tool-use formatting for local scripts and Home Assistant / n8n automations.

* **Medium (12B – 14B) — *Reliable Multi-Step Tool Use*:**

  * **Mistral-Nemo (12B) - Abliterated / Hermes-3-Nemo**: Native function-calling architecture with low JSON syntax failure rates.

  * **Qwen 2.5 (14B) Instruct - Abliterated** (`Huihui-ai`): High accuracy when choosing between multiple tools and parsing complex API responses.

* **Large (24B – 70B) — *Autonomous & Complex Agents*:**

  * **Mistral-Small-24B - Abliterated**: Fast, deterministic JSON and tool-calling performance ideal for agentic loops.

  * **Hermes 3 - Llama 3.1 (70B)** (`NousResearch`): Premier open-weights model for complex, multi-turn autonomous agent orchestration.

## 🧠 Best Uncensored Reasoning Models (Thinking / CoT)

*Models that generate explicit `<think>...</think>` Chain-of-Thought blocks before answering—ideal for math, logic puzzles, root-cause debugging, and strategic planning without censored thought processes.*

* **Small (7B – 8B) — *Fast Step-by-Step Logic*:**

  * **DeepSeek-R1-Distill-Qwen (7B) - Abliterated** (`Huihui-ai`): Brings strong step-by-step math and logic verification to 6GB–8GB GPUs.

  * **DeepSeek-R1-Distill-Llama (8B) - Abliterated** (`Huihui-ai`): Solid reasoning capabilities combined with Llama-3's natural phrasing.

* **Medium (14B) — *Balanced Reasoning Power*:**

  * **DeepSeek-R1-Distill-Qwen (14B) - Abliterated** (`Huihui-ai`): Major jump in multi-step deduction, algorithmic planning, and constraint satisfaction.

  * **QwQ (32B) - Abliterated** *(see Large below for full version; 14B distill merges also available)*: Focused specifically on deep analytical reasoning.

* **Large & Massive (32B – 70B+) — *Deep Research & Complex Problem Solving*:**

  * **QwQ (32B) - Abliterated** (`Huihui-ai`): Alibaba's dedicated reasoning model with safety refusals removed; rivals much larger models on hard logic and coding problems.

  * **DeepSeek-R1-Distill-Qwen (32B) - Abliterated** (`Huihui-ai`): Exceptional mathematical, scientific, and architectural reasoning.

  * **DeepSeek-R1-Distill-Llama (70B) - Abliterated**: Heavyweight reasoning model for 48GB+ VRAM or 64GB+ Unified Memory workstations.

## 📦 Complete Directory by Parameter Size

### 🪶 Ultra-Light Models (1B – 4B)

* **Dolphin 2.9.4 Llama 3.2 (3B)** (`Cognitive Computations`) — Fully uncensored fine-tune with zero refusals and solid instruction-following.

* **Qwen 2.5 (3B) - Abliterated** (`Huihui-ai`) — Orthogonalized weight modification removes refusal directions while preserving basic coding and math.

* **Qwen 2.5 VL (3B) - Abliterated** (`Huihui-ai`) — Ultra-lightweight uncensored vision-language model.

### 🚀 Small Models (7B – 9B)

* **Hermes 3 - Llama 3.1 (8B)** (`NousResearch`) — Best overall 8B all-rounder for general chat, tool calling, and structured JSON.

* **Qwen 2.5 Coder (7B) - Abliterated** (`Huihui-ai`) — Best-in-class small model for unrestricted programming and scripting.

* **L3-8B-Stheno-v3.2** (`Sao10K`) — Top-tier 8B model specifically crafted for creative writing and character roleplay.

* **DeepSeek-R1-Distill-Qwen (7B) - Abliterated** (`Huihui-ai`) — Compact Chain-of-Thought reasoning model.

* **Qwen 2.5 VL (7B) - Abliterated** (`Huihui-ai`) — Compact multimodal vision model.

### 🧠 Medium Models (12B – 14B)

* **Qwen 2.5 (14B) Instruct - Abliterated** (`Huihui-ai`) — Best overall mid-range generalist for chat, coding, and tool calling.

* **NemoMix-Unleashed (12B)** (`MarinaraSpaghetti`) — Premier 12B merge for uncensored roleplay and creative storytelling.

* **Qwen 2.5 Coder (14B) - Abliterated** (`Huihui-ai`) — Peak coding and structured data quality in the medium tier.

* **DeepSeek-R1-Distill-Qwen (14B) - Abliterated** (`Huihui-ai`) — Strong medium-tier thinking model for math and logic.

* **Llama 3.2 Vision (11B) - Abliterated** (`Huihui-ai`) — Mid-sized multimodal model for image analysis.

### 🧩 Mixture of Experts (MoE)

* **DeepSeek-Coder-V2-Lite (16B Total / 2.4B Active) - Abliterated** — Fast inference speed with broad coding knowledge.

* **Dolphin 2.9.2 Mixtral (8x7B / 47B Total)** (`Cognitive Computations`) — Classic uncensored MoE powerhouse (requires \~26GB+ RAM/VRAM).

### 🐘 Large & Massive Models (22B – 70B+)

* **Mistral-Small-24B - Abliterated** — High-intelligence generalist, tool-caller, and creative writer for 16GB–24GB VRAM systems.

* **QwQ (32B) / DeepSeek-R1-Distill (32B) - Abliterated** — Flagship local reasoning models.

* **Qwen 2.5 Coder (32B) - Abliterated** (`Huihui-ai`) — Flagship local coding model.

* **Llama 3.3 (70B) - Abliterated / Dolphin 3.0** — Top-tier open-weights overall generalist, writer, and assistant.

## 🛠️ Terminology Guide

* **Offline-First / Local Inference:** Running models directly on your local CPU, GPU, or Apple Silicon without sending prompts to external servers or requiring an active internet connection after downloading weights.

* **Open-Source / Open-Weights:** Models whose trained parameter weights (and often training/abliteration code or inference engines) are publicly released for self-hosting and modification, subject to each upstream model's specific license.

* **Uncensored (Fine-tuned):** Models trained from a base checkpoint using datasets scrubbed of refusals (e.g., *"As an AI language model..."*).

* **Abliterated:** A technique that identifies the specific "refusal direction" in a model's residual stream and mathematically projects it out of the weights—requiring zero retraining and preserving original intelligence.

* **GGUF Quantization (`Q4_K_M`, `IQ4_XS`, `Q8_0`):** Compressed model formats used by `llama.cpp`, Ollama, LM Studio, and KoboldCpp.

  * **`Q4_K_M`:** The universal default—cuts file size by \~70% with almost no noticeable quality loss.

  * **`IQ4_XS`:** Slightly smaller 4-bit quant (\~10% smaller than `Q4_K_M`), great for squeezing models onto tight VRAM limits.

  * **`Q8_0`:** Near-lossless 8-bit quality for users with abundant VRAM or Unified Memory.

* **`mmproj` (Multimodal Projector):** A companion file required alongside a Vision LLM's main GGUF file to translate images into tokens the model can understand.

## 🚀 Quick Start Guide (Offline & Open-Source)

### 1. Recommended Software by Goal (All Run 100% Locally)

* **Open-Source Core Engine (`llama.cpp` / `llama-server`):** The lightweight, open-source C/C++ engine powering most local GGUF inference across CPU, NVIDIA (CUDA), AMD (Vulkan/ROCm), and Apple Silicon (Metal) with zero cloud calls:

  ```
  # Example: Run a local GGUF model completely offline with llama-server
  ./llama-server -m ./models/Qwen2.5-14B-Instruct-abliterated.Q4_K_M.gguf -ngl 99 -c 16384 --port 8080
  
  
  ```

* **Fast CLI & Local API (`Ollama`):** Easy local model runner and OpenAI-compatible API server on Windows, macOS, and Linux (disconnect network or bind locally once downloaded):

  ```
  # Overall daily driver example
  ollama run hermes3:8b
  
  # Coding example
  ollama run huihui_ai/qwen2.5-coder-abliterate:7b
  
  # Reasoning example
  ollama run huihui_ai/deepseek-r1-abliterate:14b
  
  # Vision example (drag & drop an image into the terminal)
  ollama run huihui_ai/qwen2.5-vl-abliterate:7b
  
  
  ```

* **Visual Interface & Offline Mode (`LM Studio`):** Built-in Hugging Face search for GGUF + `mmproj` files, slider controls for GPU layers, an OpenAI-compatible local server, and an **Offline Mode** toggle for air-gapped or disconnected use.

* **Open-Source Roleplay & Custom Tuning (`KoboldCpp` + `SillyTavern`):** Open-source single-executable backend supporting NVIDIA (CuBLAS), AMD/Intel (Vulkan), Apple (Metal), and CPU, paired with the open-source SillyTavern character/lorebook frontend.

### 2. Recommended Sampler Settings

* **For Overall Daily Chat & General Tasks:**

  * **Temperature:** `0.6` – `0.7` (balanced creativity and accuracy)

  * **Min-P:** `0.05`

  * **Context Length:** `8192` – `16384`

* **For Coding & Tool Calling:**

  * **Temperature:** `0.1` – `0.2` (deterministic, accurate syntax & JSON)

  * **Top-P:** `0.9`

  * **Context Length:** `8192` – `32768`

* **For Reasoning (`<think>` Models):**

  * **Temperature:** `0.6` (prevents repetitive loops inside `<think>` blocks)

  * **Top-P:** `0.95`

  * **Context Length:** `16384` – `32768` *(reasoning chains consume significant context tokens)*

* **For Roleplay & Creative Writing:**

  * **Temperature:** `0.8` – `1.1` (creative, varied word choice)

  * **Min-P:** `0.05` – `0.1` (cuts off incoherent tokens without hurting creativity)

  * **Repetition Penalty:** `1.05` – `1.1`