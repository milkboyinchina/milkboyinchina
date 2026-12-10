# Hey, I'm Milkboy ☕

**Linux Infrastructure & AI Engineer** — backend services, zero-trust networking, and on-device LLM inference on modest hardware.

📍 Indonesia · 🌍 Remote worldwide · 💼 Open to freelance / contract / full-time  
📫 [webmaster@milkboy.my.id](mailto:webmaster@milkboy.my.id) · 🌐 [milkboy.my.id](https://www.milkboy.my.id) · 🐙 [github.com/milkboyinchina](https://github.com/milkboyinchina)

I build practical systems that run fast, cost almost nothing to host, and don't fall over when the internet blinks.

I believe most modern software is absurdly overengineered. If an application needs 16GB of RAM and four cloud microservices just to serve text, the architecture is broken. I'd rather squeeze 110% performance out of modest hardware than burn money on cloud bills.

---

### 🛠️ The Workbench (Things You Can Actually Click)

* **[localmind-litertllm](https://github.com/milkboyinchina/localmind-litertllm)** — *my fork of [abdulmominsakib/localmind](https://github.com/abdulmominsakib/localmind), with my commits merged upstream*
  A beautiful, fast, privacy-respecting Android/iOS LLM app: run GGUF and LiteRT models fully offline on-device, or connect to Ollama, LM Studio, and any OpenAI-compatible server (with MCP tool support). No middleware, no tracking, no hidden subscriptions — just you and your models.
  My merged contributions: let users import their own LiteRT (`.litertlm`) models and cleaned up on-device model management in [#127](https://github.com/abdulmominsakib/localmind/pull/127), plus Hugging Face-style sorting in model search in [#173](https://github.com/abdulmominsakib/localmind/pull/173).
  *This replaces my shelved ANAIS experiment — same idea (a phone as a private AI node), but built on a real Flutter app instead of a from-scratch C++ daemon.*

* **[Milkys-Sound-Booster-EQ](https://github.com/milkboyinchina/Milkys-Sound-Booster-EQ)**  
  A native Android audio app in Kotlin (on [Google Play](https://play.google.com/store/apps/details?id=com.milkys.soundbooster)): amplify system audio up to 200%, a 5-band graphic equalizer with presets, floating quick-control bubble and Quick Settings tile, safety-capped so you don't blow your speakers. 13 locales, because stock phone audio isn't loud enough in any language.

* **[grav-ai-chatbot](https://github.com/milkboyinchina/grav-ai-chatbot)**  
  A production-grade AI chatbot plugin for Grav CMS with local SQLite RAG vector search, multi-provider LLM failover, and multi-layer prompt-injection guardrails.  
  *Yes, the live demo on [milkboy.my.id](https://www.milkboy.my.id) is powered by a janky Intel Celeron N4100 mini-PC* running quantized Qwen via a private NetBird tunnel. At ~3.6 tokens/sec it’s not breaking speed records, but tight context trimming keeps it snappy in real time. (Don't judge me, I'm not made of money).

* **[microvnc-relay](https://github.com/milkboyinchina/microvnc-relay)**  
  A sub-35MB VNC relay gateway in Go for Raspberry Pi, Orange Pi, and other low-RAM Linux boxes: zero disk caching, real-time bandwidth meters, two-hop latency tracking, and NetBird mesh support. Built for the machines that actually sit in wiring closets, not the ones in a datacenter brochure.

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

### 🚧 Currently in the Works

* **[shifter-680m](https://github.com/milkboyinchina/shifter-680m)** — *experimental, my fork of [busterwood/shifter-780m](https://github.com/busterwood/shifter-780m)*
  Trying to do something the easy way says you shouldn't: run 35B-class MoE models (Qwen3.6-35B-A3B) fast on an AMD APU with a Radeon 680M iGPU, pure Vulkan, zero ROCm/CUDA. RDNA2 doesn't have the 780M's cooperative-matrix toys, so this is shader-level porting, WMMA gating, and fallbacks — the upstream 780M benchmark numbers are theirs, mine are still being chased.

---

### Stack I Actually Trust
`Linux` · `NetBird` · `Docker` · `Bash` · `Go` · `PHP / Grav CMS` · `Python / Django` · `PostgreSQL` · `SQLite` · `Ollama` · `Kotlin` · `Flutter` · `Vulkan`
