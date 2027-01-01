# Agents

### OpenClaw
Link: https://github.com/openclaw/openclaw
Stars: ★ 397.2k
What it does: Personal AI assistant that runs on your machine and acts across your apps and chat platforms.
Use it when: You want an always-on agent that does tasks for you outside the editor.
Works with: Any OS; bring your own model
Install: `npm install -g openclaw@latest` then `openclaw onboard --install-daemon`

### Hermes Agent
Link: https://github.com/NousResearch/hermes-agent
Stars: ★ 278.7k
What it does: Nous Research's terminal agent with configurable tools and model providers that learns as you use it.
Use it when: You want an open-source CLI agent and the freedom to pick your own model.
Works with: macOS, Linux; many model providers
Install: `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`

### Paperclip
Link: https://github.com/paperclipai/paperclip
Stars: ★ 126.1k
What it does: App for managing a team of AI agents at work: roles, tasks and oversight.
Use it when: You run several agents on real business work and need to organise them.
Works with: Claude Code, Codex and others
Install: `npx paperclipai@latest onboard --yes`

### OpenDesign
Link: https://github.com/nexu-io/open-design
Stars: ★ 114.3k
What it does: Collaborative AI design workspace: start from a brief and let your coding agent build prototypes, websites and motion that follow your design system. A paid cloud plan also exists.
Use it when: You want design work done by the coding agent you already use, with templates and design systems.
Works with: Claude Code, Codex and other agent CLIs it finds on your machine; macOS, Windows, Linux from source
Install: Desktop app from open-design.ai or its GitHub releases

### career-ops
Link: https://github.com/career-ops-hq/career-ops
Stars: ★ 92.1k
What it does: Job search agent: scans boards, scores each job against your CV, tailors resume and cover letter, tracks applications.
Use it when: You are job hunting and want your coding assistant to do the legwork. You still press Submit.
Works with: Claude Code, Codex, OpenCode
Install: `npx @santifer/career-ops init`

### MiroFish
Link: https://github.com/666ghj/MiroFish
Stars: ★ 89.1k
What it does: Multi-agent simulation engine: give it seed material such as news, a policy draft or a story, and it builds a world of AI agents, runs the simulation and writes a report you can question. AGPL.
Use it when: You want to rehearse how people might react to an event, a policy or a plot. Treat the output as a simulation, not a forecast, and start with short runs: it uses a lot of LLM tokens.
Works with: Any OpenAI-compatible LLM API, Zep Cloud for memory; Docker. [MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline) runs it on Ollama and Neo4j instead.
Install: `git clone https://github.com/666ghj/MiroFish.git`, `cp .env.example .env` and add your LLM and Zep keys, then `docker compose up -d`

### Ruflo
Link: https://github.com/ruvnet/ruflo
Stars: ★ 85.9k
What it does: Agent harness for Claude Code and Codex: runs swarms of agents on one task, with plugins and an MCP server.
Use it when: You want several agents to split up and work through a big task together.
Works with: Claude Code, Codex; Needs: Node
Install: `npx ruflo@latest init` in your project, then give Claude Code a task

### AI Job Search
Link: https://github.com/ai-job-search-dev/ai-job-search
Stars: ★ 77.5k
What it does: Job application framework on Claude Code: scrapes postings, ranks the fits, tailors your CV and cover letters, and prepares interviews.
Use it when: You are job hunting and want a structured, local workflow. Keep your copy private: `/setup` writes your personal data into tracked files.
Works with: Claude Code; Needs: Python 3.10+, Bun, LaTeX
Install: Clone it into a private repo (steps in its README), then run `claude` and `/setup`

### DeepTutor
Link: https://github.com/HKUDS/DeepTutor
Stars: ★ 70.2k
What it does: Personal AI tutor: chat about your own documents, solve problems step by step, generate questions, and track what you have learned.
Use it when: You learn from papers, books or course material and want a tutor that remembers you.
Works with: Hosted and local models; desktop app (macOS, Windows), Docker or pip
Install: `docker run --rm -p 127.0.0.1:3782:3782 -v deeptutor-data:/app/data ghcr.io/hkuds/deeptutor:latest`, or the desktop app from its releases

### Multica
Link: https://github.com/multica-ai/multica
Stars: ★ 62.6k
What it does: Workspace where you assign issues to coding agents like teammates: they pick up work, report progress, raise blockers and hand it back for review. Apache-2.0 with extra terms: hosting it for others needs a paid licence, and the branding must stay.
Use it when: You run several agent CLIs and want one board to give them work and track it.
Works with: Claude Code, Codex and other agent CLIs; desktop app or self-host
Install: Desktop app from multica.ai/download, or self-host: `curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash -s -- --with-server`, then `multica setup self-host`

### nanobot
Link: https://github.com/HKUDS/nanobot
Stars: ★ 51.2k
What it does: Lightweight, self-hosted personal AI agent in Python: chat from the browser, terminal or chat apps, with files, memory, tools and scheduled tasks.
Use it when: You want your own small assistant on a laptop or cheap server.
Works with: Hosted and local model providers; Python 3.11+
Install: `curl -fsSL https://raw.githubusercontent.com/HKUDS/nanobot/main/scripts/install.sh | sh`

### OpenMAIC
Link: https://github.com/THU-MAIC/OpenMAIC
Stars: ★ 49.9k
What it does: Tsinghua University's open-source multi-agent classroom: give it a topic or a document and AI teachers and classmates run a lesson with slides, whiteboard and discussion, or guide you through a project milestone by milestone. MIT; brings no model of its own.
Use it when: You want to learn a subject, or build a course, as an interactive class rather than a chat.
Works with: Your own provider key, or local models through Ollama or Lemonade; Docker, or Node.js 22.19+ with pnpm
Install: Try the [live demo](https://open.maic.chat/), or self-host: clone the repo, add a key to `.env.local`, then `docker compose up --build`

### Freefall
Link: https://github.com/walidboulanouar/freefall
Stars: ★ 48.5k
What it does: Voice and screen agent for macOS: you talk, it watches your screen and clicks and types for you, with a safety check before risky actions. MIT. New project (December 2026). Your whole screen goes to the model provider you pick, so use a local model for private work; the app is not signed with an Apple Developer ID yet.
Use it when: You want to control your Mac by voice, or hand an agent tasks in apps that have no API.
Works with: OpenAI, Anthropic, Gemini, OpenRouter, Ollama or LM Studio, or your ChatGPT plan through Codex; macOS 14+ on Apple silicon (Windows and Linux in preview)
Install: `curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh`

### Sellbird
Link: https://github.com/ethanplusai/sellbird
Stars: ★ 13.4k
What it does: Outreach agent (formerly Harvey) that finds companies that fit your customer, finds the person who decides, verifies their email, writes and sends personal cold emails and handles replies. AGPL-3.0; runs on your machine, and nothing is sent until you approve it. Cold email is regulated (CAN-SPAM, GDPR, PECR and others), so check the rules where you send.
Use it when: You sell to businesses and want an agent to run cold outreach from your own mailbox.
Works with: Claude Code on a Claude Pro or Max plan, or Codex on a ChatGPT plan; Needs: Python 3.11+ and a mailbox
Install: `git clone https://github.com/ethanplusai/sellbird && cd sellbird && claude`, then say "set up Sellbird for me"

### Comp AI CRM
Link: https://github.com/trycompai/crm
Stars: ★ 12.6k
What it does: Agent-first CRM from the Comp AI team: an agent runs on its own schedule, researches contacts and companies, and writes only facts it has evidence for; weak evidence becomes a suggestion for a person to confirm. Works with no data-vendor keys, using your own emails and meetings.
Use it when: You want a self-hosted CRM where an agent keeps records up to date instead of your sales team.
Works with: Self-host on Bun, Postgres and Docker; built for Vercel (AI Gateway, Sandbox)
Install: `git clone https://github.com/trycompai/crm.git && cd crm`, `cp .env.example .env`, `bun install`, `docker compose up -d`, `bun run db:deploy`, then `bun run dev`

### Cloudflare OS
Link: https://github.com/cloudflare/cloudflare-os
Stars: ★ 12.3k
What it does: Cloudflare's internal AI workspace: agent chat with company context, sandboxed mini-apps and guardrails.
Use it when: You want to give a whole company safe AI agents and build your own version of it.
Works with: Cloudflare Workers; pnpm
Install: Clone, then `pnpm run-local`

### Mailflare
Link: https://github.com/hieunc229/mailflare
Stars: ★ 9.8k
What it does: Self-hosted alternative to Google Workspace: email on your own domain, calendar, booking links and Drive, with built-in AI agents that search mail, draft replies and manage events, plus an MCP server for other AI tools. Receiving and sending can be free (Cloudflare Email Routing, Resend or SES free tiers); a hosted Mailflare Cloud is paid. AGPL-3.0.
Use it when: You want your own mail and calendar that your agents can read and act on.
Works with: Cloudflare Workers, Docker or Vercel; any MCP client
Install: One-click Deploy to Cloudflare from the repo, or `docker compose up -d` after editing `.env.docker`

### OhMyGame
Link: https://github.com/WhiteTowerAI/ohmygame
Stars: ★ 7.1k
What it does: Desktop studio where an agent makes a whole game from a description: design doc, art, code, and one canvas for images, video, 3D models, animation and sound. Plugins cover Godot, Unity, Unreal Engine, Blender, Aseprite and Tiled. Apache-2.0; ships without a model. Release builds send usage data and crash reports until you turn that off in Settings → About; the Windows build is not code-signed yet.
Use it when: You want to make a game with AI, from a web game in Phaser or Three.js to a project in your own engine.
Works with: Claude Code, Codex, OpenCode, or 40+ model providers with your own keys; macOS (Apple silicon), Windows
Install: Download from [ohmygame.ai](https://ohmygame.ai) only: an unofficial look-alike GitHub repo serves its own installer

### Orkas
Link: https://github.com/Orkas-AI/Orkas
Stars: ★ 5.6k
What it does: MIT-licensed desktop workspace where Commander coordinates specialist agents and supported coding assistants around a project goal. The packaged app needs sign-in and gives 500 free credits for its built-in model; after that, buy credits, take a paid plan or use your own keys.
Use it when: You want code changes and the research or release notes that go with them to use the same project files and context.
Works with: macOS, Windows; supported local Claude Code, Codex and OpenCode; managed models or your own provider
Install: Desktop app from [GitHub releases](https://github.com/Orkas-AI/Orkas/releases)

### OpenComputer
Link: https://github.com/diggerhq/opencomputer
Stars: ★ 2.2k
What it does: Open-source alternative to Devin: mention `@Computer` in a Slack thread and a coding agent works on the task on its own machine while your team watches and steers. A paid cloud also exists.
Use it when: Your team wants to hand coding tasks to an agent from Slack and get pull requests back, self-hosted.
Works with: Claude Code, Codex, OpenCode; Slack; self-host on AWS, GCP or Azure plus Cloudflare Workers
Install: Cloud at app.opencomputer.dev, or self-host following docs.opencomputer.dev/self-hosting

### Alook
Link: https://github.com/alookai/alook
Stars: ★ 1.7k
What it does: Open-source workspace where people and the coding agents running on their own machines share rooms, channels and DMs; each agent keeps one identity across rooms. Desktop app, or the browser on a computer or phone. Apache-2.0; the hosted service at alook.ai has a free plan and paid plans. Agents run with permission prompts off (Claude Code in bypass mode, Codex with full access), so anyone in a room can have your agent run commands on your machine: invite only people you trust.
Use it when: You and your team want to talk to and coordinate local coding agents in shared rooms alongside teammates, from desktop or mobile.
Works with: Claude Code, Codex, Cursor, OpenCode, Pi, Grok, Antigravity; macOS, Windows, Linux; Needs: Node.js 22.12+
Install: `npx @alook/app onboard`, or connect a local runtime at alook.ai
