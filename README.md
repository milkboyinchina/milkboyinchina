# Hey, I'm Milkboy ☕

**Linux Infrastructure & AI Engineer.** Backend services, zero trust networking, and running LLMs locally on hardware that has no business doing that.

📍 Indonesia · 🌍 Remote worldwide · 💼 Open to freelance / contract / full-time  
📫 [webmaster@milkboy.my.id](mailto:webmaster@milkboy.my.id) · 🌐 [milkboy.my.id](https://www.milkboy.my.id) · 🐙 [github.com/milkboyinchina](https://github.com/milkboyinchina)

I build practical systems that run fast, cost almost nothing to host, and don't fall over when the internet blinks.

I believe most modern software is absurdly overengineered. If an application needs 16GB of RAM and four cloud microservices just to serve text, the architecture is broken. I'd rather squeeze 110% performance out of modest hardware than burn money on cloud bills.

---

### 🛠️ The Workbench (Things You Can Actually Click)

* **[localmind-litertllm](https://github.com/milkboyinchina/localmind-litertllm)** *(my fork of [abdulmominsakib/localmind](https://github.com/abdulmominsakib/localmind), commits merged upstream)*
  An Android/iOS LLM chat app. Runs GGUF and LiteRT models offline on the phone itself, or talks to Ollama, LM Studio, and basically any OpenAI compatible server. MCP tools included too. No tracking, no subscription nonsense.
  Stuff I merged upstream: importing your own LiteRT (`.litertlm`) models and a cleanup of on-device model management in [#127](https://github.com/abdulmominsakib/localmind/pull/127), plus Hugging Face style sorting in model search in [#173](https://github.com/abdulmominsakib/localmind/pull/173).
  *This is where my old ANAIS experiment ended up. ANAIS is shelved. LocalMind does the same job (phone as a private AI node) without me writing a whole C++ daemon from scratch.*

* **[Milkys-Sound-Booster-EQ](https://github.com/milkboyinchina/Milkys-Sound-Booster-EQ)**  
  A native Android audio app in Kotlin (on [Google Play](https://play.google.com/store/apps/details?id=com.milkys.soundbooster)): amplify system audio up to 200%, a 5-band graphic equalizer with presets, floating quick-control bubble and Quick Settings tile, safety-capped so you don't blow your speakers. 13 locales, because stock phone audio isn't loud enough in any language.

* **[shifter-680m](https://github.com/milkboyinchina/shifter-680m)** *(my fork of [busterwood/shifter-780m](https://github.com/busterwood/shifter-780m); the Radeon 680M port is [merged upstream](https://github.com/busterwood/shifter-780m/pull/29))*
  Got Shifter running on a Radeon 680M iGPU (RDNA2). This chip has no WMMA cooperative matrix stuff, so I wrote Wave32 fallback shaders for the prefill path, attention, EXL3 GEMM, and the vision path. It runs Qwen4-35B-A3B (EXL3 3.17bpw) with MTP speculative decoding and vision, up to 131K context on a 32GB machine. My last bench: roughly 520 tok/s prefill on a 3.5K prompt (llama.cpp Vulkan manages 142 on the same box) and 34 tok/s decode with MTP K=4. Setup guide is `docs/shifter-680m-user-guide.md`.

* **[grav-ai-chatbot](https://github.com/milkboyinchina/grav-ai-chatbot)**  
  A production-grade AI chatbot plugin for Grav CMS with local SQLite RAG vector search, multi-provider LLM failover, and multi-layer prompt-injection guardrails.  
  *Yes, the live demo on [milkboy.my.id](https://www.milkboy.my.id) is powered by a janky Intel Celeron N4100 mini-PC* running quantized Qwen via a private NetBird tunnel. At ~3.6 tokens/sec it’s not breaking speed records, but tight context trimming keeps it snappy in real time. (Don't judge me, I'm not made of money).

* **[microvnc-relay](https://github.com/milkboyinchina/microvnc-relay)**  
  A sub-35MB VNC relay gateway in Go for Raspberry Pi, Orange Pi, and other low-RAM Linux boxes. Zero disk caching, live bandwidth meters, two-hop latency tracking, NetBird mesh support. Made for the little boxes sitting in wiring closets.

* **[agents-boilerplate](https://github.com/milkboyinchina/agents-boilerplate)**  
  Reusable, model-agnostic agent tooling for AI coding assistants: question, handoff, traffic-light, and tier-routing protocols you can drop into any workspace. For when you're CTO-ing a team of AIs instead of fighting them one prompt at a time.

* **[docker-lamp-grav](https://github.com/milkboyinchina/docker-lamp-grav)**  
  My personal Docker LAMP environment. No bloated layers: just Apache, PHP 8.3/8.4, MariaDB, and automated bash backup scripts that do their job and get out of the way.

* **[api-indonesia.com](https://api-indonesia.com)**  
  A clean, fast directory and documentation portal for public Indonesian APIs. Built on flat-file Grav CMS so pages load instantly without database connection pools crashing under traffic spikes.

---

### 💼 What I Do When I'm Not Tinkering

Most of my heaviest work isn't public on GitHub because it runs behind private client firewalls:

* **Zero-Trust Remote Access for SMEs (NetBird Mesh):**  
  Fixing the classic small business nightmare: remote staff need access to office file servers and internal tools, but opening router ports to the public internet is an invitation for bots to brute-force the network. I deploy zero-port NetBird mesh overlays that give staff secure access while giving managers granular control over who can touch what.

* **MilkTechERP (Sovereign Business Platform):**  
  A self-hosted, air-gapped business OS built with Django and PostgreSQL for businesses tired of paying monthly SaaS extortion. Handles real-world Indonesian statutory tax compliance (PPh 21 TER, BPJS, e-Faktur) and cryptographic Merkle WORM audit trails over private peer-to-peer networks.  
  👉 *[Read the architecture breakdown](https://www.milkboy.my.id/blog/sovereign-erp-architecture)*

* **AI Technical Due Diligence for Angel Investors:**  
  Cutting through startup hype for early-stage investors. I audit raw benchmark logs, inspect codebases, and stress-test GPU compute burn rates to figure out if a pitch deck has real mathematical breakthroughs or is just burning investor runway on marketing.

* **Minimal-Downtime SysOps:**  
  Server migrations, reverse proxy routing, and keeping production systems humming on budget Linux VPS setups.

---

### Stack I Actually Trust
`Linux` · `NetBird` · `Docker` · `Bash` · `Go` · `PHP / Grav CMS` · `Python / Django` · `PostgreSQL` · `SQLite` · `Ollama` · `Kotlin` · `Flutter` · `Vulkan`
