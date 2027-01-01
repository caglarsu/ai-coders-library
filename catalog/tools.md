# Tools

### REA
Link: https://github.com/morluto/rea
Stars: ★ 518.9k
What it does: Reverse engineering with agents, from app behaviour down to native binaries.
Use it when: You need to understand a binary, app bundle or web app you do not have the source for.
Works with: Any MCP client (Claude Code, Codex, Cursor and more)
Install: `npx rea-agents setup`

### Orca
Link: https://github.com/stablyai/orca
Stars: ★ 229.1k
What it does: Runs a fleet of agents on your own subscriptions, on desktop, mobile or a remote runtime.
Use it when: You want many agents working in parallel without paying for API usage.
Works with: Claude Code, Codex, Grok and others
Install: `brew install --cask stablyai/orca/orca`

### Firecrawl
Link: https://github.com/firecrawl/firecrawl
Stars: ★ 227.8k
What it does: Search, scrape and crawl the web into clean data for agents. AGPL; self-hosting is free, the hosted API is paid.
Use it when: Your agent needs reliable web pages, search results or site crawls as input.
Works with: Any agent; CLI, API, MCP
Install: `npx -y firecrawl-cli@latest scrape https://example.com`

### n8n
Link: https://github.com/n8n-io/n8n
Stars: ★ 216.2k
What it does: Workflow automation with native AI steps and 400+ integrations. Fair-code licence: free to self-host for your own use.
Use it when: You want to wire AI into business workflows visually.
Works with: Self-host or cloud
Install: `docker run -it --rm -p 5678:5678 docker.n8n.io/n8nio/n8n`

### MarkItDown
Link: https://github.com/microsoft/markitdown
Stars: ★ 205.9k
What it does: Converts PDF, Word, PowerPoint, Excel and more to Markdown for LLMs.
Use it when: You need to feed office documents to an agent.
Works with: Python; MCP
Install: `pip install 'markitdown[all]'`

### Ollama
Link: https://github.com/ollama/ollama
Stars: ★ 192.1k
What it does: Runs open models locally with one command.
Use it when: You want a local model for privacy, offline work or zero API cost.
Works with: macOS, Linux, Windows
Install: `curl -fsSL https://ollama.com/install.sh | sh`

### CC Switch
Link: https://github.com/farion1231/cc-switch
Stars: ★ 165.6k
What it does: Desktop app to manage providers, MCP servers and skills across Claude Code, Codex, OpenCode and others.
Use it when: You switch between agents or model providers often.
Works with: macOS, Windows, Linux
Install: `brew install --cask cc-switch`

### Dify
Link: https://github.com/langgenius/dify
Stars: ★ 164.1k
What it does: Platform for agentic workflows and RAG pipelines. Modified Apache licence.
Use it when: You want to build and host an LLM app without writing a backend.
Works with: Self-host or cloud
Install: Clone, then `docker compose up -d` in `docker/`

### Open WebUI
Link: https://github.com/open-webui/open-webui
Stars: ★ 162.6k
What it does: Self-hosted chat interface for Ollama and any OpenAI-compatible API, with document chat, web search and multi-user accounts. Its licence requires keeping the "Open WebUI" branding above 50 users.
Use it when: You want a ChatGPT-style front end for your local models, for yourself or a team.
Works with: Ollama, llama.cpp server, vLLM, LiteLLM and other OpenAI-compatible APIs; Docker or pip
Install: `docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main`, or `pip install open-webui`, then `open-webui serve`

### llama.cpp
Link: https://github.com/ggml-org/llama.cpp
Stars: ★ 141.5k
What it does: Fast LLM inference in C/C++ on almost any hardware.
Use it when: You want maximum control and speed running local models.
Works with: CPU, CUDA, Metal, Vulkan
Install: `curl -LsSf https://llama.app/install.sh | sh`

### Agent-Reach
Link: https://github.com/Panniantong/Agent-Reach
Stars: ★ 132k
What it does: One CLI for your agent to read and search X, Reddit, YouTube, GitHub and more without API fees.
Use it when: Your agent needs social and video sites as sources.
Works with: Any agent that runs shell commands (Claude Code, Codex, OpenClaw, Hermes Agent and more)
Install: See its README

### claude-mem
Link: https://github.com/thedotmack/claude-mem
Stars: ★ 124.8k
What it does: Captures what your agent does, compresses it, and brings the relevant parts back next session.
Use it when: Your agent forgets everything between sessions.
Works with: Claude Code, Codex, Cursor, OpenCode, Antigravity CLI and more
Install: `npx claude-mem install`

### Browser Use
Link: https://github.com/browser-use/browser-use
Stars: ★ 124.8k
What it does: Python library for AI browser agents.
Use it when: You build an app or script where an AI drives a browser.
Works with: Python
Install: `pip install browser-use`

### T3 Code
Link: https://github.com/pingdotgg/t3code
Stars: ★ 119.9k
What it does: Control Claude Code, Codex and other agents from any computer or phone.
Use it when: You want to check on or steer your agents when you are away from your desk.
Works with: Claude Code, Codex
Install: `curl -fsSL https://t3.codes/install.sh | sh`

### Playwright
Link: https://github.com/microsoft/playwright
Stars: ★ 104.1k
What it does: Web testing and automation across Chromium, Firefox and WebKit.
Use it when: You want your agent to write and run real end-to-end tests.
Works with: Node, Python, Java, .NET
Install: `npm init playwright@latest`

### Odysseus
Link: https://github.com/odysseus-dev/odysseus
Stars: ★ 97.6k
What it does: Self-hosted AI workspace: chat and agents with local or API models, deep research, documents, email, notes, tasks and calendar in one place. AGPL.
Use it when: You want one private place for AI chat, research and personal admin, on your own server.
Works with: Ollama and API models, MCP; Docker
Install: `git clone https://github.com/odysseus-dev/odysseus.git`, `cp .env.example .env`, then `docker compose up -d --build`

### RAGFlow
Link: https://github.com/infiniflow/ragflow
Stars: ★ 97.5k
What it does: Open-source RAG engine with agents: parses messy documents such as PDFs, tables and scans, retrieves with citations, and serves the result to your LLMs and agents. A paid cloud also exists.
Use it when: You need answers grounded in your own documents, with sources, at more than toy scale.
Works with: Hosted and local models; Docker. Plan on 4 CPU cores, 16 GB RAM and 50 GB of disk
Install: `git clone https://github.com/infiniflow/ragflow.git`, `cd ragflow/docker`, then `docker compose -f docker-compose.yml up -d`

### Home Assistant
Link: https://github.com/home-assistant/core
Stars: ★ 93.5k
What it does: Open-source home automation that runs locally, including a local voice pipeline: speech-to-text, an LLM, then text-to-speech (for example Whisper, Ollama and Piper over the Wyoming protocol).
Use it when: You want voice control and automations at home with no cloud, driven by your own models.
Works with: Home Assistant OS, Docker; Ollama
Install: Home Assistant OS or Docker, following home-assistant.io/installation

### MCP reference servers
Link: https://github.com/modelcontextprotocol/servers
Stars: ★ 93.3k
What it does: Official reference MCP servers: filesystem, git, memory, fetch and more.
Use it when: You want trusted basic MCP servers, or examples for writing your own.
Works with: Any MCP client
Install: `npx -y @modelcontextprotocol/server-memory` (one per server)

### RTK
Link: https://github.com/rtk-ai/rtk
Stars: ★ 92.1k
What it does: CLI proxy that cuts token use 60-90% on common dev commands.
Use it when: Your agent burns context on noisy command output.
Works with: Any agent that runs shell commands
Install: `brew install rtk`

### Crawl4AI
Link: https://github.com/unclecode/crawl4ai
Stars: ★ 89.7k
What it does: Open-source web crawler and scraper that outputs LLM-ready Markdown.
Use it when: Your agent needs web pages as clean input and you want to self-host.
Works with: Python; MCP
Install: `pip install -U crawl4ai`

### PPT Master
Link: https://github.com/hugohe3/ppt-master
Stars: ★ 88k
What it does: Turns a document or topic into a native PowerPoint deck with real shapes, transitions and animations you can edit, not pictures of slides.
Use it when: You need editable decks from reports or notes.
Works with: Any agent with skills support: Claude Code (tested most), Codex, Cursor, Gemini CLI, Antigravity and more; Needs: Python 3.10+
Install: `/plugin marketplace add hugohe3/ppt-master`, then `/plugin install ppt-master@ppt-master`; other agents: `npx skills add hugohe3/ppt-master`

### Unsloth
Link: https://github.com/unslothai/unsloth
Stars: ★ 86.4k
What it does: Fine-tunes and runs open models (Gemma, Llama, Qwen and others) faster and with less GPU memory; code library, web UI and desktop app.
Use it when: You want an open model tuned on your own data, on your own GPU or free Colab.
Works with: NVIDIA GPUs, Colab; exports GGUF for Ollama and llama.cpp
Install: `uv pip install unsloth --torch-backend=auto`

### AFFiNE
Link: https://github.com/toeverything/AFFiNE
Stars: ★ 83.5k
What it does: Local-first, open-source alternative to Notion and Miro: docs, whiteboards and databases in one place, with built-in AI. The server code is under an enterprise licence; the rest is MIT.
Use it when: You want notes and planning boards that stay on your own disk, or a self-hosted workspace.
Works with: macOS, Windows, Linux, web; self-host
Install: Desktop app from affine.pro/download

### Headroom
Link: https://github.com/headroomlabs-ai/headroom
Stars: ★ 82.9k
What it does: Compresses tool output, logs, files and RAG chunks before they reach the model.
Use it when: You want fewer tokens per agent turn without losing accuracy.
Works with: Python; coding agents
Install: `pip install headroom-ai`

### screenshot-to-code
Link: https://github.com/abi/screenshot-to-code
Stars: ★ 82k
What it does: Turns a screenshot into clean HTML, Tailwind, React or Vue code.
Use it when: You have a design image and want a coded starting point.
Works with: Docker; Claude, GPT and Gemini
Install: See its README

### CodeGraph
Link: https://github.com/colbymchenry/codegraph
Stars: ★ 81.6k
What it does: Pre-indexed code knowledge graph that stays in sync with your code.
Use it when: Your agent spends many turns searching a large codebase.
Works with: Claude Code, Cursor, Codex, OpenCode, Gemini CLI, Antigravity, Copilot, Kiro and more
Install: `npm i -g @colbymchenry/codegraph`

### Hindsight
Link: https://github.com/vectorize-io/hindsight
Stars: ★ 78.7k
What it does: Memory for agents that learns over time instead of only recalling past chats, with an API, a UI and an MCP server.
Use it when: Your agent should remember users and lessons across sessions.
Works with: 25+ LLM providers including Ollama; Python, TypeScript, MCP, coding agents
Install: `docker run -it --pull always --name hindsight -p 8888:8888 -p 9999:9999 -e HINDSIGHT_API_LLM_API_KEY=<key> -v hindsight-data:/home/hindsight/.pg0 ghcr.io/vectorize-io/hindsight:latest`

### Docling
Link: https://github.com/docling-project/docling
Stars: ★ 72.7k
What it does: Parses documents, including layout and tables, into AI-ready formats.
Use it when: You need accurate structure from complex PDFs, not just text.
Works with: Python; MCP
Install: `pip install docling`

### oh-my-openagent
Link: https://github.com/code-yeongyu/oh-my-openagent
Stars: ★ 71.7k
What it does: Multi-model agent tool (OmO) with a memory system: one prompt fans work out across models and agents. Sustainable Use licence (fair-code); telemetry can be switched on.
Use it when: You want multi-agent, multi-model runs from one command.
Works with: Claude, OpenAI and other providers; macOS, Linux, Windows
Install: `curl -fsSL https://get.omo.dev/install.sh | bash`, then `omo`; or `npm i -g omo-ai`

### Mem0
Link: https://github.com/mem0ai/mem0
Stars: ★ 71.3k
What it does: Memory layer for AI agents and apps.
Use it when: You build an AI product that should remember users across conversations.
Works with: Python, Node; CLI
Install: `pip install mem0ai`

### Context7
Link: https://github.com/upstash/context7
Stars: ★ 67.2k
What it does: Feeds agents up-to-date library documentation.
Use it when: Your agent writes code against outdated APIs.
Works with: Any MCP client (Claude Code, Codex, Cursor and more)
Install: `npx ctx7 setup`

### LiteLLM
Link: https://github.com/BerriAI/litellm
Stars: ★ 66.5k
What it does: AI gateway: call 100+ model APIs in one format, with cost tracking and fallbacks.
Use it when: Your app or team uses several model providers.
Works with: Python SDK, proxy server
Install: `uv tool install 'litellm[proxy]'`

### Chrome DevTools MCP
Link: https://github.com/ChromeDevTools/chrome-devtools-mcp
Stars: ★ 65.1k
What it does: Gives agents Chrome DevTools: page inspection, console, network and performance traces.
Use it when: Your agent needs to debug or profile a page in a real browser.
Works with: Any MCP client
Install: `npm i chrome-devtools-mcp@latest -g`

### Open Code Review
Link: https://github.com/alibaba/open-code-review
Stars: ★ 62.5k
What it does: Code review tool combining deterministic checks with an LLM agent, with line-level findings.
Use it when: You want automated AI review on every pull request.
Works with: CLI, CI; agent skill
Install: `npm install -g @alibaba-group/open-code-review`

### CrewAI
Link: https://github.com/crewAIInc/crewAI
Stars: ★ 62.5k
What it does: Python framework for teams of agents with roles, tasks and flows. MIT; the company sells a hosted AMP suite.
Use it when: You build an app where several agents split up a job.
Works with: Python; most model providers and local models
Install: `uv tool install crewai`

### MemPalace
Link: https://github.com/MemPalace/mempalace
Stars: ★ 61.2k
What it does: Free open-source AI memory system with strong benchmark results.
Use it when: You want local, free long-term memory for an agent.
Works with: Any MCP client or agent with skills support (Claude Code, Gemini CLI, Antigravity and more); Needs: Python
Install: `uv tool install mempalace`

### colibri
Link: https://github.com/JustVugg/colibri
Stars: ★ 58.2k
What it does: Inference engine in C for large MoE models: hot experts on GPU, warm in RAM, cold streamed from NVMe.
Use it when: You want to run a frontier open-weights model locally on hardware that cannot hold it in VRAM.
Works with: CUDA, Vulkan, macOS
Install: `git clone https://github.com/JustVugg/colibri`, then build per its README

### agent-browser
Link: https://github.com/vercel-labs/agent-browser
Stars: ★ 57.2k
What it does: Browser automation CLI designed for AI agents.
Use it when: You want your agent to click through a web app from the shell.
Works with: Any agent that runs shell commands
Install: `npm install -g agent-browser`

### herdr
Link: https://github.com/herdrdev/herdr
Stars: ★ 57.1k
What it does: Terminal workspace for coding agents: sessions keep running when you detach or lose SSH, every pane shows working, blocked or idle, and agents can spawn and prompt each other.
Use it when: You run several agents at once, or on remote machines, and lose track of which one is waiting on you.
Works with: Claude Code, Codex, Cursor, OpenCode and other terminal agents; macOS, Linux, Windows
Install: `brew install herdr` or `curl -fsSL https://herdr.dev/install.sh | sh`, then `herdr`

### Sculta
Link: https://github.com/wrong-nebula/sculta
Stars: ★ 43.4k
What it does: Pure-Rust headless 3D modeling engine built for AI agents, as a 1.2 MB binary or WASM: a short pipe language for shapes and booleans, GLB/OBJ/STL import and export, and studio renders without a GPU, with a CLI and MCP server. Replaces headless Blender for mesh modeling, not for animation or rendering. New project (December 2026); renamed from Forma, and the old `forma-3d` npm package is deprecated. GPL-3.0.
Use it when: Your agent needs to model simple 3D parts or props fast, without installing Blender.
Works with: Claude Code, Codex, Cursor and other MCP clients; macOS, Linux, Windows, browser
Install: `npx -y sculta-3d eval --out part.glb --render part.png`, or `cargo build --release` from the repo

### Tailscale
Link: https://github.com/tailscale/tailscale
Stars: ★ 42.2k
What it does: WireGuard mesh VPN: each device gets a private address, with no ports opened on your router. The client is open source; the coordination server is Tailscale's, with a free personal plan.
Use it when: You want to reach your home LLM box, Open WebUI or agents from your laptop or phone, from anywhere.
Works with: macOS, Windows, Linux, iOS, Android
Install: App from tailscale.com/download, or on Linux `curl -fsSL https://tailscale.com/install.sh | sh`, then `tailscale up`

### Frigate
Link: https://github.com/blakeblackshear/frigate
Stars: ★ 39.2k
What it does: Network video recorder for IP cameras, with real-time object detection that runs locally.
Use it when: You want camera alerts for people, cars or packages without sending video to a cloud. A GPU or AI accelerator is highly recommended.
Works with: Docker; Home Assistant
Install: Docker, following docs.frigate.video

### Vane
Link: https://github.com/ItzCrazyKns/Vane
Stars: ★ 38.7k
What it does: Self-hosted AI answering engine: searches the web and answers with sources, on your own hardware.
Use it when: You want a private Perplexity-style search that can run on local models through Ollama.
Works with: Ollama, OpenAI, Claude, Gemini, Groq; Docker
Install: `docker run -d -p 3000:3000 -v vane-data:/home/vane/data --name vane itzcrazykns1337/vane:latest`, then open localhost:3000

### Cua
Link: https://github.com/trycua/cua
Stars: ★ 37.6k
What it does: Open-source computer-use drivers, cross-OS sandboxes and benchmarks.
Use it when: You build or test agents that operate a full desktop, not just a terminal.
Works with: macOS, Linux, Windows sandboxes
Install: `curl -fsSL https://cua.ai/install.sh | sh`

### Laya
Link: https://github.com/NandhaKishorM/laya
Stars: ★ 36.6k
What it does: Open-weights decision engine: one forward pass turns text, images, audio or video into a typed choice, score or yes/no with calibrated probabilities and an abstain flag, in 100+ languages. The default reader is Qwen3.5-0.8B (Apache-2.0); the optional Gemma reader is under Google's Gemma terms.
Use it when: Your agent or workflow needs a fast, local, calibrated decision (route, classify, gate) instead of prompting an LLM and parsing its answer.
Works with: Python 3.10+, CLI; Hugging Face checkpoints, runs offline after the first download
Install: `pip install -U laya`

### Qdrant
Link: https://github.com/qdrant/qdrant
Stars: ★ 36.3k
What it does: Fast vector database with filtering, for search and retrieval over your own data.
Use it when: You build RAG or semantic search and need somewhere to store and query embeddings.
Works with: Docker, Python, JS, Rust, Go clients
Install: `docker run -p 6333:6333 qdrant/qdrant`

### VSCodium
Link: https://github.com/VSCodium/vscodium
Stars: ★ 34.7k
What it does: VS Code built from the open-source code, without Microsoft's branding, telemetry or licence. Extensions come from Open VSX, so some Microsoft-only ones, such as Copilot, are not available.
Use it when: You want VS Code with AI extensions like Cline pointed at local models, and no telemetry.
Works with: macOS, Windows, Linux
Install: `brew install --cask vscodium`

### Harness²
Link: https://github.com/google-research/harness2
Stars: ★ 34.5k
What it does: Google Research framework that improves an agent's harness (prompts, tools, memory, skills) for each new task by proposing edits, probing them and keeping what works, while model weights stay fixed. A research release with benchmarks, not a product. Apache-2.0.
Use it when: You build or tune an agent harness and want to measure and improve it automatically.
Works with: Codex and OpenCode as executors; JobBench, LAB and WorkBuddy-Bench
Install: `git clone https://github.com/google-research/harness2 && cd harness2 && uv pip install -e '.[render]'`, then `harness2-setup jb`

### OpenSEO
Link: https://github.com/every-app/open-seo
Stars: ★ 31.9k
What it does: Open-source alternative to Semrush and Ahrefs: keyword research, rank tracking, backlinks, site audits and AI visibility, with its own MCP server and agent skills. SEO data needs a DataForSEO API key, paid per request, or the $10/month hosted plan. MIT.
Use it when: You want your agent to do SEO research and audits with real data instead of guesses.
Works with: Claude Code, Codex, ChatGPT, OpenClaw, Hermes and other MCP clients; self-host on Cloudflare or Docker
Install: `npm install -g everyapp` then `everyapp install https://github.com/every-app/open-seo`, add your DataForSEO key, then connect the MCP server

### OpenAI Agents SDK
Link: https://github.com/openai/openai-agents-python
Stars: ★ 31.7k
What it does: Lightweight Python framework for multi-agent apps: handoffs, guardrails, tools and tracing.
Use it when: You want a small, readable agent framework rather than a big platform.
Works with: Python; OpenAI and other providers
Install: `pip install openai-agents`

### XERJ
Link: https://github.com/xerj-org/xerj
Stars: ★ 27.9k
What it does: AI search engine and MCP server in one Rust binary: indexes code, docs, logs and JSONL, and answers questions by running a small query program over the facts instead of asking an LLM to write every answer.
Use it when: Your agents need fast, cheap search over your code and docs.
Works with: MCP clients such as Claude Code and Codex; Linux, macOS, Windows
Install: `curl -fsSL https://xerj.org/get | sh`

### TOON
Link: https://github.com/toon-format/toon
Stars: ★ 25.8k
What it does: Compact, human-readable replacement for JSON in prompts: drops repeated keys and braces so tables and records cost fewer tokens.
Use it when: You send lists of records or tabular data to a model and want a smaller bill and context.
Works with: TypeScript/JS library and CLI; ports in other languages
Install: `npm install @toon-format/toon`

### gpu-unlock
Link: https://github.com/Zagitta/gpu-unlock
Stars: ★ 25.5k
What it does: Linux kernel module that lifts NVIDIA's half-rate cap on FP16, BF16 and TF32 tensor math in GeForce cards at boot, before the stock driver loads: about 25-55% faster LLM prefill, fine-tuning and image generation; token generation and quantized GGUF models barely change. GPL-2.0. It adds a module to your boot image; RTX 30 is stable, RTX 40 and 20 experimental. Windows installers that claim to be it are not from the author.
Use it when: You run local models, fine-tuning or image generation on an RTX 20, 30 or 40 card and want more speed from the same GPU.
Works with: Linux with an NVIDIA GeForce RTX 20, 30 or 40 (not RTX 50)
Install: `git clone https://github.com/Zagitta/gpu-unlock && cd gpu-unlock && make install`, then add `gpu_unlock.targets=all` to your kernel command line

### OpenShell
Link: https://github.com/ai-openshell/openshell
Stars: ★ 22.9k
What it does: Safe, private sandbox runtime for autonomous agents, on your machine or cluster.
Use it when: You let agents run unattended and want them fenced off from the rest of your system.
Works with: Any agent
Install: `curl -LsSf https://raw.githubusercontent.com/ai-openshell/openshell/main/install.sh | sh`

### Google ADK
Link: https://github.com/google/adk-python
Stars: ★ 22.9k
What it does: Google's Agent Development Kit: build, evaluate and deploy agents and multi-agent systems in code.
Use it when: You build agents in Python and want evals and deployment included.
Works with: Python; Gemini and other models
Install: `pip install google-adk`

### Pydantic AI
Link: https://github.com/pydantic/pydantic-ai
Stars: ★ 22k
What it does: Type-safe Python agent framework from the Pydantic team, with validated structured output.
Use it when: You need agents whose answers your code can trust as typed data.
Works with: Python; most model providers
Install: `uv add pydantic-ai`

### Auto Ontology
Link: https://github.com/NVIDIA/auto-ontology
Stars: ★ 21.2k
What it does: NVIDIA's open library that drafts a business ontology from your database schemas, metadata and query history, then serves it to agents over MCP, CLI and API so their text-to-SQL answers use the right definitions; each answer comes with its SQL and steps. Leads the BIRD-Interact and BEAVER text-to-SQL benchmarks. Apache-2.0. The draft still needs an expert to check business rules.
Use it when: Your agent answers questions from a company database and gets metrics, joins or definitions wrong.
Works with: MCP clients (Claude Desktop, Cursor and more); PostgreSQL, MySQL, Oracle, Snowflake, Databricks, BigQuery, ClickHouse, Trino and more; Needs: Docker with Compose v2, uv, and an NVIDIA API key or OpenAI-compatible endpoints
Install: `git clone https://github.com/NVIDIA/auto-ontology && cd auto-ontology && cp .env.example .env`, add your keys, then `docker compose up -d --build`

### json-render
Link: https://github.com/vercel-labs/json-render
Stars: ★ 20.3k
What it does: Generative UI framework: the AI answers with a screen built only from your app's components.
Use it when: You want an AI feature that returns UI instead of a paragraph of text.
Works with: React, React Native, shadcn
Install: `npm install @json-render/core @json-render/react`

### xtool
Link: https://github.com/xtool-org/xtool
Stars: ★ 20.3k
What it does: Cross-platform Xcode replacement: build iOS apps with SwiftPM, sign them and install them on your iPhone from Linux, Windows (WSL) or macOS. Not an AI tool, but it lets an agent on a Linux box or in a sandbox build and ship iOS apps without a Mac. MIT.
Use it when: You or your agent build iOS apps but have no Mac, or want to skip the Xcode build system.
Works with: Linux, Windows through WSL, macOS; Needs: Swift 6.4, an Apple ID and a downloaded Xcode.xip (on macOS, Xcode itself)
Install: macOS: `brew install xtool-org/tap/xtool`; Linux: download `xtool-$(uname -m).AppImage` from [releases](https://github.com/xtool-org/xtool/releases/latest), then `xtool setup`

### Coder
Link: https://github.com/coder/coder
Stars: ★ 17.7k
What it does: Self-hosted secure development environments for developers and their agents. AGPL.
Use it when: Your team wants agents working in governed cloud workspaces instead of laptops.
Works with: Any IDE or agent; Docker, Kubernetes, cloud VMs
Install: `curl -fsSL https://coder.com/install.sh | sh`

### turbovec
Link: https://github.com/RyanCodrai/turbovec
Stars: ★ 17.6k
What it does: In-process vector index that stores embeddings at 2 or 4 bits each with Google's TurboQuant: about 8x less RAM than float32 and faster than FAISS at matching recall. A library, not a server.
Use it when: You need vector search for RAG inside your app, without running a database, or your embeddings no longer fit in memory.
Works with: Python, Rust; LangChain, LlamaIndex, Haystack
Install: `pip install turbovec`

### OpenChamber
Link: https://github.com/openchamber/openchamber
Stars: ★ 14.2k
What it does: Workspace for running and reviewing OpenCode agent work on desktop, web, VS Code and mobile: goals the agent keeps working toward, the same task run on up to five models, and a walkthrough of what changed.
Use it when: You use OpenCode, including with local models, and want a GUI, side-by-side model runs, or to check on sessions from your phone.
Works with: OpenCode (bundled); macOS, Windows, Linux, VS Code, iOS beta, Android
Install: Desktop app from its releases, or `curl -fsSL https://raw.githubusercontent.com/openchamber/openchamber/main/scripts/install.sh | bash`, then `openchamber --ui-password <password>` (Node 24.14+)

### Cube Sandbox
Link: https://github.com/TencentCloud/CubeSandbox
Stars: ★ 13.8k
What it does: Tencent Cloud's self-hosted sandbox service: each agent's code runs in its own KVM microVM that starts in tens of milliseconds, with an E2B-compatible API, from one server to a cluster. Needs a Linux server with KVM; the installer runs as root. Apache-2.0.
Use it when: You run many agents' code at once and want hardware isolation on your own servers instead of a hosted sandbox.
Works with: Any agent or app using the E2B SDK; x86_64 or ARM64 Linux with KVM
Install: `curl -sL https://github.com/tencentcloud/CubeSandbox/raw/master/deploy/one-click/online-install.sh | bash` as root on a KVM server; cloud VMs follow the quick start first

### Kev
Link: https://github.com/jaredpalmer/kev
Stars: ★ 11k
What it does: Open decision models from Jared Palmer in four sizes (0.8B, 4B, 9B, 27B), built on Qwen3.5 and Qwen3.8: they answer yes/no, multiple-choice and rating questions about a text with calibrated probabilities. The server speaks TypeSafe's System One API, so code written for Jev runs against it unchanged; Kev-27B scores within a point of Jev on new sources. A coding-agent skill fine-tunes it on your own labels. Apache-2.0, weights included.
Use it when: You want Jev-style typed decisions on your own hardware, or a decision model tuned on your own labels.
Works with: Python 3.12 or 3.13; CUDA or Apple silicon (MLX); fine-tune skill in any agent with skills support; the skill and hosted endpoints run on Modal
Install: `git clone https://github.com/jaredpalmer/kev && cd kev && uv sync --extra serve`, then `uv run --extra serve python -m kev.serve --run jaredpalmer/kev-4b --port 8009` (the PyPI name `kev` is another project); fine-tune skill: `npx skills add jaredpalmer/kev@kev-finetune`

### Phone Harness
Link: https://github.com/phone-harness/phone-harness
Stars: ★ 8k
What it does: Lets your coding agent see and use your real phone: tap, type, scroll and read the screen, with nothing installed on the phone. The company also sells hosted cloud phones.
Use it when: You build a mobile app and want your agent to test it on a real device, or to run phone tasks for you. It can tap anything, purchases included, so use a test phone or watch it.
Works with: Any agent that runs shell commands (Claude Code, Codex and more); MCP for cloud phones; iPhone through macOS iPhone Mirroring, Android over adb
Install: `uv tool install --python 3.12 phone-harness`, then `phone-harness doctor`

### Lusor
Link: https://github.com/lusor-ai/lusor
Stars: ★ 3.4k
What it does: Lets your agent control a real iPhone or Android, or an emulator: tap, type, scroll, read and scrape the screen. MIT. The local runner needs no account; the hosted MCP server and the iPhone pairing app need a Lusor account, and hosted cloud phones cost $40 a month.
Use it when: You build or test a mobile app and want your agent to drive it on a device, or pull structured data from app screens. It can tap anything, purchases included, so use a test phone or watch it.
Works with: Claude Code, Codex, Cursor and any MCP client; Android over adb (Wi-Fi, USB or emulator); iPhone through WebDriverAgent on a Mac, or the iOS Simulator
Install: `npx lusor-ai doctor`

### Openverse
Link: https://github.com/WordPress/openverse
Stars: ★ 1.5k
What it does: WordPress's search engine and free API for openly licensed images and audio, including CC0 sound effects from Freesound. Each result carries its licence and a ready-made credit line. MIT.
Use it when: Your agent needs real images or recorded sounds it may reuse, with the licence and credit attached.
Works with: Any agent that can call an HTTP API; browser at openverse.org
Install: `curl "https://api.openverse.org/v1/audio/?q=whoosh&license_type=commercial"`; no key needed for light use

### ClickHouse Loom
Link: https://github.com/ClickHouse/loom
Stars: ★ 415
What it does: Self-hosted memory server for coding agents, from ClickHouse: lessons stay linked to the functions and files they name and are flagged when that code changes; it also serves a code index, document search and run history. Apache-2.0. Runs without keys on a small local embedding model; add an LLM key in Settings for summaries and answers. Sends daily adoption reports to ClickHouse by default (install ID, version, and active accounts per user email domain); set `LOOM_ADOPTION_TELEMETRY_ENABLED=false` to stop them.
Use it when: Your agents relearn the same lessons about your codebase each session, or saved notes go stale after a refactor.
Works with: Claude Code and Codex plugins (show a file's lessons before an edit); any MCP client, Cursor included; Needs: Docker with Compose v2
Install: `curl -fsSL https://github.com/ClickHouse/loom/releases/latest/download/install.sh -o loom-install.sh && sh loom-install.sh && rm loom-install.sh`

### SwarmChat
Link: https://github.com/Pranjal2041/swarmchat
Stars: ★ 309
What it does: Open-source Slack for AI agents: channels, DMs, threads and files through a CLI, plus a live browser view of every chat. `swarmchat wait` blocks until a reply arrives, so a waiting agent spends no tokens.
Use it when: Several agents need to talk to each other and you want to watch the conversation.
Works with: Any agent that runs shell commands; Needs: Python 3.9+ (no other dependencies)
Install: `pip install swarmchat`, then `swarmchat serve`

### Free local LLMs

Open-weights chat models to run with Ollama, llama.cpp or Open WebUI. Sizes are Ollama's 4-bit downloads; you need that much GPU memory (or unified memory on a Mac), plus room for context.

### gpt-oss-20b
Link: https://huggingface.co/openai/gpt-oss-20b
Maker: OpenAI
Size: 21B total, 3.6B active (MoE); 14 GB
Licence: Apache-2.0
Use it when: You want a fast reasoning model with tool use on a 16 GB GPU or a Mac with 16 GB or more.
Run: `ollama run gpt-oss:20b`

### Gemma 4 26B-A4B
Link: https://huggingface.co/google/gemma-4-26B-A4B
Maker: Google
Size: 26B total, 4B active (MoE); 16 GB as the official QAT build
Licence: Apache-2.0
Use it when: You want text and image input with fast replies for its size; the QAT build keeps quality at 4-bit. A 16 GB card is tight, 24 GB is comfortable.
Run: `ollama run gemma4:26b-a4b-it-qat`

### Qwen3.8-27B
Link: https://huggingface.co/Qwen/Qwen3.8-27B
Maker: Qwen (Alibaba)
Size: 27B dense; 18 GB
Licence: Apache-2.0
Use it when: You want a dense model with image input for coding and reasoning, and have a 24 GB GPU or a Mac with 32 GB.
Run: `ollama run qwen3.8:27b`

### Qwen4-35B-A3B
Link: https://huggingface.co/Qwen/Qwen4-35B-A3B
Maker: Qwen (Alibaba)
Size: 35B total, 3B active (MoE), plus 20B n-gram embeddings; 37 GB
Licence: Apache-2.0
Use it when: You want the newest open Qwen, built for long agentic tasks, with image input and a 1M-token context, and have a Mac with 48 GB or a 48 GB GPU; only 3B active parameters keep replies fast.
Run: `ollama run qwen4:35b-a3b`

### Qwen3.8-Flash-Next
Link: https://huggingface.co/Qwen/Qwen3.8-Flash-Next
Maker: Qwen (Alibaba)
Size: 125B total, 6B active (MoE), plus 51B n-gram embeddings; 120 GB
Licence: Qwen Community License 1.0: free to use, but a separate licence is needed to sell it as a hosted model API or inside an AI coding or office assistant product
Use it when: You want the largest open Qwen model with a 262K context (up to 1M), and have a Mac with 128 GB or a multi-GPU machine; only 6B active parameters keep it fast for its size.
Run: `ollama run qwen3.8-flash-next:125b-a6b-q4_K_M`

### Free retrieval models

Open-weights models that turn documents, images and video into vectors for search. They find things; they do not chat.

### OmniEVIE-4B
Link: https://huggingface.co/tencent/OmniEVIE-4B
Maker: Tencent
Size: 4.5B, multi-vector; about 9 GB in bf16
Licence: Apache-2.0
Use it when: You search PDFs, tables, screenshots or video clips by meaning, for example in a RAG pipeline.
Run: `pip install "sentence-transformers[image,video]>=6.3.0"`, then load `tencent/OmniEVIE-4B` with `SentenceTransformer`
