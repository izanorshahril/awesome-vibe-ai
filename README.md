# Awesome Vibe AI

> A curated map of AI tools, agents, models, apps, and platforms for builders who want to explore, prototype, automate, and ship with modern AI.

This README combines patterns from broad AI directories, LLM app cookbooks, generative AI lists, agent directories, and practical tool indexes. It favors open source, developer accessibility, and useful tool categories over enterprise procurement lists.

<!-- viberaven:begin -->
Generated reference pages: [Summary](docs/SUMMARY.md), [Setups](docs/setups.md), [Guide](docs/guide.md), [Timeline](docs/timeline.md), [Glossary](docs/glossary.md).
<!-- viberaven:end -->

The VibeRaven reference pages use the reviewed corpus snapshot dated in the [summary](docs/SUMMARY.md).
The summary reports how many distinct channels and authors discussed each tool.

## Contents

- [Major AI Ecosystems and Multi-Product Providers](#major-ai-ecosystems-and-multi-product-providers)
  - [Western AI Ecosystems](#western-ai-ecosystems)
  - [Eastern / Asian AI Ecosystems](#eastern--asian-ai-ecosystems)
  - [Open-Source Teams](#open-source-teams)
- [LLM APIs and Model Gateways](#llm-apis-and-model-gateways)
- [Open Models and Reasoning Models](#open-models-and-reasoning-models)
- [Decision Models](#decision-models)
- [Local and Self-Hosted AI](#local-and-self-hosted-ai)
- [AI Chatbots and Multi-Model Interfaces](#ai-chatbots-and-multi-model-interfaces)
- [AI Coding and Developer Tools](#ai-coding-and-developer-tools)
  - [IDE and Editor Assistants](#ide-and-editor-assistants)
  - [Terminal and Autonomous Coding Agents](#terminal-and-autonomous-coding-agents)
  - [Coding Agent Managers](#coding-agent-managers)
  - [Code Review](#code-review)
- [Agent Frameworks and Orchestration](#agent-frameworks-and-orchestration)
- [Personal and Always-On Agents](#personal-and-always-on-agents)
- [Shared Workspaces for People and Agents](#shared-workspaces-for-people-and-agents)
- [Agent Skills and Plugins](#agent-skills-and-plugins)
- [Workflows and Best Practices](#workflows-and-best-practices)
- [LLM Applications, Workflow Nodes, and Templates](#llm-applications-workflow-nodes-and-templates)
- [Browser, Desktop, and Workflow Agents](#browser-desktop-and-workflow-agents)
  - [Browser and Computer Use](#browser-and-computer-use)
  - [Workflow Automation](#workflow-automation)
- [Image Generation and Visual Design](#image-generation-and-visual-design)
- [Video Generation and Visual Media](#video-generation-and-visual-media)
- [Audio and Music Generation](#audio-and-music-generation)
- [Voice and Speech AI](#voice-and-speech-ai)
- [3D Asset Generation](#3d-asset-generation)
- [World Models and Robotics](#world-models-and-robotics)
- [RAG, Search, and Context Infrastructure](#rag-search-and-context-infrastructure)
  - [Web Search and External Retrieval](#web-search-and-external-retrieval)
  - [Vector Databases](#vector-databases)
  - [Graph RAG and Knowledge Graph Retrieval](#graph-rag-and-knowledge-graph-retrieval)
  - [Agent Memory Systems](#agent-memory-systems)
  - [Document Ingestion and RAG Processing](#document-ingestion-and-rag-processing)
  - [Full-Stack RAG Engines and Systems](#full-stack-rag-engines-and-systems)
- [Evaluation and Observability](#evaluation-and-observability)
- [Security for AI and Agents](#security-for-ai-and-agents)
- [Infrastructure, Deployment, and MLOps](#infrastructure-deployment-and-mlops)
- [Benchmarks and Leaderboards](#benchmarks-and-leaderboards)

## Major AI Ecosystems and Multi-Product Providers

Everything notable from one provider or team in one place.
Many of these products appear again in the category they belong to.

### Western AI Ecosystems

| Provider | Product | Description |
| --- | --- | --- |
| **Amazon** | [Amazon Bedrock](https://aws.amazon.com/bedrock/) | Cloud foundation model hosting, agent, and RAG service. |
| | [Amazon Ergo](https://aws.amazon.com/products/ergo/) | Open-weight mixture-of-experts model for coding and agents, with 1.1 trillion parameters. |
| | [Amazon Nova](https://aws.amazon.com/nova/) | Family of hosted foundation models and services on AWS. |
| | [Chronos](https://github.com/amazon-science/chronos-forecasting) | Open pretrained models for time series forecasting. |
| | [Infinity](https://aws.amazon.com/blogs/opensource/introducing-infinity-a-runtime-for-extreme-agent-concurrency) | Open-source runtime for running very large numbers of agents that spend most of their time waiting on tools. |
| | [Kiro](https://kiro.dev/) | Agents that plan, build, review, and verify code in an IDE, CLI, web, and mobile app. |
| | [Kiro Crew](https://kiro.dev/crew) | Open-source persistent workspace that remembers context and coordinates agents across tools. |
| | [Strands Agents](https://github.com/strands-agents/harness-sdk) | Open-source SDK for building and controlling an agent harness in Python and TypeScript. |
| **Anthropic** | [Claude](https://claude.ai/) | Flagship long-context web assistant for writing, coding, document analysis, and artifacts. |
| | [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | Python SDK for building agents on the Claude Code harness. |
| | [Claude API](https://www.anthropic.com/api) | Developer API for Claude models supporting vision, tool use, and computer use. |
| | [Claude Code](https://www.anthropic.com/claude-code) | Terminal-first autonomous coding agent for direct project edits. |
| | [Claude Code Review](https://claude.com/product/code-review) | Agents that review GitHub pull requests, verify what they find, and rank it by severity. |
| | [Claude Cowork](https://claude.com/product/cowork) | Hands-off knowledge work in Claude, from connected data to finished documents and decks. |
| | [Claude Design](https://claude.com/product/design) | Turns a description into on-brand visuals and prototypes that can be refined and handed off. |
| | [Claude Duet](https://claude.com/product/claude-duet) | Proactive agent by Anthropic that watches connected apps, sends briefs, and picks up tasks. |
| | [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) | Hosted agent harness for long-running and asynchronous work. |
| | [Claude Models](https://claude.dev/blog/which-claude-model-should-you-build-with) | Guide to the Fable, Opus, Sonnet, and Haiku models and how to use them together. |
| | [Claude Plugins](https://github.com/anthropics/claude-plugins-official) | Official directory of Claude Code plugins. |
| | [Claude Security](https://claude.com/product/claude-security) | Scans a codebase, validates the findings, and recommends patches; in beta for Enterprise. |
| | [Claude Ship](https://claude.com/product/claude-ship) | Reviews pull requests, pushes fixes, and applies a team's approval policy. |
| | [Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) | Lightweight tool that limits the file and network access of any process, without a container. |
| | [Skills](https://github.com/anthropics/skills) | Anthropic's public repository of Agent Skills. |
| **Google** | [Agent Substrate](https://github.com/agent-substrate/substrate) | Open-source system that hosts agents at scale and snapshots them while idle. |
| | [Antigravity](https://antigravity.google/) | Agentic AI coding platform and ecosystem available across CLI, Desktop, IDE extension, and SDK. |
| | [Antigravity SDK](https://github.com/google-antigravity/antigravity-sdk-python) | Python library for building agents on the Antigravity harness. |
| | [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Lets coding agents inspect and debug a live Chrome browser. |
| | [DESIGN.md](https://github.com/google-labs-code/design.md) | File format that describes a visual identity to coding agents, with a checker for tokens and contrast. |
| | [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) | Plugin where one agent drafts a specification with full context and fresh agents review it without that context. |
| | [Gemini](https://gemini.google.com/) | Google's AI assistant for the web, phone, and desktop, connected to Workspace. |
| | [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Open-source terminal agent powered by Gemini for local developer workflows. |
| | [Gemini Decisions API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api) | Answers up to 1,000 yes/no, choice, or score questions about text, images, audio, video, or PDFs in one request. |
| | [Gemini Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1) | Full-duplex audio and video conversation models for apps and voice agents. |
| | [Gemini Notebook](https://notebook.google/) | Research assistant that answers from your own sources and makes audio overviews and sites, formerly NotebookLM. |
| | [Gemini Omni](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash) | Model family that generates and edits short video through the Gemini API. |
| | [Gemini Skills](https://github.com/google-gemini/gemini-skills) | Official skills for the Gemini API, SDK, and model use. |
| | [Gemini Spark](https://gemini.google/overview/productivity/) | Background agent by Google for tasks across Workspace and connected apps, now called Tasks in Gemini. |
| | [Gemini Transcribe](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1) | Speech-to-text with streaming, long batch audio, and custom vocabulary. |
| | [Gemma Models](https://github.com/google-deepmind/gemma) | Lightweight open-weight model family designed for local device execution. |
| | [Genie 4](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation) | World model by Google DeepMind that generates interactive environments. |
| | [Google ADK](https://github.com/google/adk-python) | Open-source agent development kit for Gemini workflows. |
| | [Google AI Studio](https://aistudio.google.com/) | Web environment for prototyping prompts and agents with the Gemini API and managing keys. |
| | [Google Flow](https://flow.google.com/) | Google's creative studio for video, images, music, and custom tools. |
| | [LangExtract](https://github.com/google/langextract) | Python library that extracts structured data from text and links each item to its place in the source. |
| | [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) | Open-source framework for running language models on phones and edge devices. |
| | [Lyria](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4) | Music model in Google Flow Music, with audio references and stem editing. |
| | [Nano Banana](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3) | Image model for precise edits, transparent backgrounds, and consistent multi-turn changes. |
| | [Stitch](https://stitch.google.com/) | Generates web and mobile interface designs from a description. |
| | [Vertex AI](https://cloud.google.com/vertex-ai) | Google Cloud enterprise platform for Gemini model tuning, serving, and MLOps. |
| **Meta** | [AudioCraft](https://github.com/facebookresearch/audiocraft) | Open-source deep learning framework for audio and music generation. |
| | [Faiss](https://github.com/facebookresearch/faiss) | Open-source library for similarity search and clustering of dense vectors. |
| | [Llama Open Models](https://github.com/meta-llama/llama-models) | Meta's earlier open-weight model family for local use, fine-tuning, and cloud deployment. |
| | [Muse](https://muse.ai) | Personal agent by Meta for goals and everyday tasks. |
| | [Muse Glimmer](https://research.meta.ai/blog/muse-glimmer-1-5) | 30B multimodal model built for coding and agents on a Mac or PC. |
| | [Muse Spark Open](https://research.meta.ai/blog/muse-spark-open) | Large open-weight model with agent abilities, able to run on a high-end desktop. |
| | [SAM 3](https://github.com/facebookresearch/sam3) | Segment Anything Model 3, for finding and separating objects in images and video. |
| **Microsoft** | [Agent Framework](https://github.com/microsoft/agent-framework) | Framework for building, orchestrating, and deploying agents and multi-agent workflows. |
| | [Agent Lightning](https://github.com/microsoft/agent-lightning) | Trainer that improves existing agents with reinforcement learning and other methods. |
| | [Freehand](https://github.com/microsoft/FreeHand) | Minimal open-source agent harness by Microsoft with one bash tool and model-managed context. |
| | [GitHub Copilot](https://github.com/features/copilot) | IDE code completion, chat, agent mode, and pull request assistance. |
| | [GitHub Copilot CLI](https://github.com/github/copilot-cli) | Official GitHub command-line assistant for Copilot workflows. |
| | [GraphRAG](https://github.com/microsoft/graphrag) | Open-source Graph-based RAG extraction and reasoning engine. |
| | [Magentic-UI](https://github.com/microsoft/magentic-ui) | Experimental agent that works across the browser and local files. |
| | [MAI Models](https://microsoft.ai/models) | Microsoft's own models for speech, voice, and images. |
| | [MarkItDown](https://github.com/microsoft/markitdown) | Python tool that converts files and office documents to Markdown. |
| | [MCP Gateway](https://github.com/microsoft/mcp-gateway) | Reverse proxy and management layer for MCP servers. |
| | [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry) | Unified cloud platform for building, evaluating, and deploying AI models. |
| | [Phi Models](https://github.com/microsoft/PhiCookBook) | Compact open model family optimized for local and edge execution. |
| | [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Open-source Model Context Protocol server for Playwright browser automation. |
| | [RD-Agent](https://github.com/microsoft/RD-Agent) | Agents that automate research and development steps for data and models. |
| | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Enterprise agent SDK for C#, Python, and Java. |
| | [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Cuts the cost of coding agents by learning from past sessions in a repository. |
| | [TUI Test](https://github.com/microsoft/tui-test) | Controls, records, and tests terminal apps, for people and agents. |
| | [UFO](https://github.com/microsoft/UFO) | Agent framework for operating apps across devices. |
| | [VibeVoice](https://github.com/microsoft/VibeVoice) | Open-source voice models. |
| **Mistral AI** | [Mistral 5](https://mistral.ai/news/mistral-5) | Current model generation, released in Flash and Nano sizes. |
| | [Mistral GitHub](https://github.com/mistralai) | Open-weight model repositories for dense and sparse mixture-of-experts models. |
| | [Mistral Platform](https://mistral.ai/) | Hosted API endpoints, Le Chat assistant, and commercial model platform. |
| | [Mistral Vibe](https://github.com/mistralai/mistral-vibe) | Minimal command-line coding agent by Mistral; the Vibe name now also covers the former Le Chat. |
| **NVIDIA** | [Cosmos](https://github.com/NVIDIA/cosmos) | Open platform of world models, datasets, and tools for physical AI. |
| | [garak](https://github.com/NVIDIA/garak) | Vulnerability scanner for language models. |
| | [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) | Framework for training very large models across many GPUs. |
| | [Nemotron](https://www.nvidia.com/en-us/ai-data-science/foundation-models/nemotron/) | Family of open multimodal models for agents and reasoning. |
| | [NOCA](https://github.com/NVIDIA/NOCA) | Open computer-use agent and CLI for desktop, browser, and terminal work. |
| | [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | Tests agent skills and plugins for quality, security, and harness compatibility. |
| | [SkillSpector](https://github.com/NVIDIA/SkillSpector) | Security scanner that looks for malicious patterns and prompt injection in agent skills. |
| | [TensorRT LLM](https://github.com/NVIDIA/TensorRT-LLM) | Python API for fast model inference on NVIDIA GPUs. |
| **OpenAI** | [ChatGPT](https://chatgpt.com/) | Flagship AI assistant with web browsing, files, voice, image generation, and deep research. |
| | [ChatGPT Space](https://chatgpt.com/features/space) | Shared documents that people and ChatGPT write and revise together. |
| | [Codex CLI](https://github.com/openai/codex) | Command-line developer agent for automated code generation and codebase editing. |
| | [Codex Security](https://github.com/openai/codex-security) | CLI and TypeScript SDK that finds, validates, and fixes security vulnerabilities. |
| | [Decisions API](https://developers.openai.com/api/docs/guides/decisions) | Checks conditions, picks from fixed options, and scores text, images, and JSON against a rubric. |
| | [Dots](https://chatgpt.com/dots) | Personal agents by OpenAI inside ChatGPT, each with its own cloud computer and memory. |
| | [GPT Models](https://openai.com/index/introducing-gpt-6-3-astra) | Announcement of GPT-6.3 Astra, the current flagship model. |
| | [GPT-Live](https://openai.com/index/introducing-gpt-live-1-2) | Full-duplex voice and video model that sees what you share while it listens and answers. |
| | [gpt-oss](https://github.com/openai/gpt-oss) | Open-weight language models by OpenAI in 120B and 20B sizes. |
| | [Images 2.6](https://openai.com/index/introducing-images-2-6) | Image generation and editing with GIF creation, in ChatGPT, Codex, and the API. |
| | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Python agent framework with handoffs, guardrails, and tracing. |
| | [OpenAI Platform / API](https://platform.openai.com/) | Developer API access to the GPT models, decisions, realtime audio, images, and embeddings. |
| | [Skills](https://github.com/openai/skills) | Skills catalog for Codex. |
| | [Skydive](https://openai.com/index/meet-skydive) | Lets ChatGPT see and operate a Mac in real time, guided by typing or voice. |
| | [Symphony](https://github.com/openai/symphony) | Turns project work into separate autonomous runs, so teams manage work instead of supervising agents. |
| | [Whisper](https://github.com/openai/whisper) | Open-source speech recognition model. |
| **Perplexity** | [Bumblebee](https://github.com/perplexityai/bumblebee) | Read-only scanner for the packages, extensions, and tools installed on a developer's computer. |
| | [Hydra](https://github.com/perplexityai/hydra) | Open-weight model for single-agent and multi-agent web research, linked here through its Rust harness, also named Hydra. |
| | [Numbat](https://github.com/perplexityai/numbat) | Shows what AI agents do on a computer, with on-device detection and optional blocking. |
| | [Perplexity Search](https://www.perplexity.ai/) | AI search engine and research assistant with cited web sources. |
| | [SPACE](https://github.com/perplexityai/SPACE) | Sandbox platform for running code from agents and users. |
| **SpaceXSI (xAI)** | [Grok](https://grok.com/) | Realtime web-connected conversational model with vision and product features. |
| | [Grok Bot](https://x.ai/bot) | Always-on agents that work in your tools from their own cloud computer. |
| | [Grok Build](https://github.com/xai-org/grok-build) | Open-source CLI build and coding agent powered by Grok. |
| | [Grok Imagine](https://grok.com/imagine) | Creates and edits images and turns them into video. |
| **Thinking Machines** | [Inkling 2](https://thinkingmachines.ai/news/inkling-2-mini) | Open-weight models that loop their middle layers to reason more per token; the Mini runs on a laptop. |
| | [Tinker](https://thinkingmachines.ai/tinker/) | API for fine-tuning open-weight models. |

### Eastern / Asian AI Ecosystems

| Provider | Product | Description |
| --- | --- | --- |
| **Alibaba / Qwen** | [Open Code Review](https://github.com/alibaba/open-code-review) | Open-source code review tool that combines fixed rules with a model. |
| | [Open Computer Use](https://github.com/QwenLM/open-computer-use) | MCP service that lets any agent control macOS, Linux, and Windows apps. |
| | [Page Agent](https://github.com/alibaba/page-agent) | JavaScript agent that controls a web page from inside it with natural language. |
| | [Qwen Chat](https://chat.qwen.ai/) | Web chat assistant for the Qwen models. |
| | [Qwen Code](https://github.com/QwenLM/qwen-code) | Open-source Qwen-powered terminal coding assistant. |
| | [Qwen Open Weights](https://huggingface.co/Qwen) | Official open-weight releases, up to Qwen4, on Hugging Face. |
| | [Qwen-Image](https://github.com/QwenLM/Qwen-Image-2.1) | Open-source image generation model. |
| | [Wan](https://github.com/Wan-Video/Wan2.2) | Open video generation models. |
| | [zvec](https://github.com/alibaba/zvec) | Lightweight vector database that runs inside the application process. |
| **Baidu** | [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | OCR toolkit that turns PDFs and images into structured data. |
| | [Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | Open OCR model for parsing long documents in one pass. |
| | [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | Model that turns images into SVG drawings. |
| **ByteDance** | [DeerFlow](https://github.com/bytedance/deer-flow) | Open-source harness for long research, coding, and creation tasks with sandboxes and subagents. |
| | [Dreamina](https://dreamina.capcut.com) | Creative suite for video, images, short dramas, and audio. |
| | [Seedance](https://seed.bytedance.com/en/seedance) | Video generation model family. |
| **DeepSeek** | [DeepInfer](https://github.com/deepseek-ai/DeepInfer) | Inference framework for serving DeepSeek models at large scale. |
| | [DeepSeek GitHub](https://github.com/deepseek-ai) | Repositories for the DeepSeek models, harness, and inference libraries. |
| | [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | Open-source agent harness where everything, including the agent loop, is a plugin. |
| | [DeepSeek Platform](https://www.deepseek.com/) | Hosted web assistant and commercial API endpoint for cost-effective inference. |
| **MiniMax** | [MiniMax Code](https://github.com/MiniMax-AI/minimax-code) | Coding agent by MiniMax, focused on cost and attention limits. |
| | [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) | Video generation model with a bundled prompt-writing skill. |
| | [MiniMax Music 3](https://github.com/MiniMax-AI/MiniMax-Music3) | Open model that creates complete songs of up to five minutes from lyrics and a description. |
| | [MiniMax Skills](https://github.com/MiniMax-AI/skills) | Skills for frontend, full-stack, mobile, and shader work. |
| **Moonshot AI / Kimi** | [Kimi Chat](https://www.kimi.com/) | Web and mobile assistant for the Kimi models. |
| | [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code) | Open-source terminal agent for coding tasks. |
| | [Kimi K3.1 Pro](https://www.kimi.ai/blog/kimi-k3-1-pro) | Open-weight model with a one-million-token context for coding, 3D modeling, and finance. |
| | [Moonshot Platform](https://platform.kimi.com/) | Developer API endpoint platform. |
| **OpenSenseNova** | [SenseNova-Decision](https://github.com/OpenSenseNova/SenseNova-Decision) | 4B open decision model for text, image, and video input. |
| | [SenseNova-Skills](https://github.com/OpenSenseNova/SenseNova-Skills) | Skills for building office assistants and productivity workflows. |
| **Tencent** | [AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) | Red-teaming platform that scans agents, skills, MCP servers, and AI infrastructure. |
| | [BrowserSkill](https://github.com/Tencent/BrowserSkill) | CLI and extension that let agents use your logged-in browser without interrupting you. |
| | [Hunyuan3D](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Turns images into 3D assets with production-ready materials. |
| | [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Open-source high-resolution video generation model. |
| | [Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory) | Memory engine and Python SDK for agents. |
| | [HY-World](https://github.com/Tencent-Hunyuan/HY-World-2.0) | World model for reconstructing, generating, and simulating 3D worlds. |
| | [Hy4](https://github.com/Tencent-Hunyuan/Hy4) | Tencent's flagship open multimodal model. |
| | [WeKnora](https://github.com/Tencent/WeKnora) | Knowledge platform that turns raw documents into a searchable, question-answering base. |
| **Xiaomi / MiMo** | [MiMo Platform](https://mimo.xiaomi.com/) | Xiaomi AI platform and model ecosystem. |
| | [MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) | Open-source developer CLI agent by Xiaomi. |
| **Zhipu AI / GLM** | [GLM GitHub](https://github.com/zai-org/GLM-5) | Open-weight model releases for reasoning and agentic tasks. |
| | [GLM-OCR](https://github.com/zai-org/GLM-OCR) | Open OCR model for documents. |
| | [ZCode](https://github.com/zai-org/ZCode) | Coding agent harness by Z.ai. |
| | [Zhipu Platform](https://open.bigmodel.cn/) | Flagship model platform and Zhipu Qingyan assistant. |

### Open-Source Teams

Teams known mainly for open projects.

| Team | Project | Description |
| --- | --- | --- |
| **Block** | [Agent Task Queue](https://github.com/block/agent-task-queue) | Local queue that stops several agents from running heavy builds and tests at the same time. |
| | [Berd](https://github.com/block/berd) | Open-source desktop app by Block for working with AI agents, built on the Goose backend. |
| | [Buzz](https://github.com/block/buzz) | Open-source, self-hostable team workspace by Block where people and agents share the same rooms and event log. |
| | [Goose](https://github.com/aaif-goose/goose) | Open-source agent started at Block, now under the Agentic AI Foundation. |
| | [Trailblaze](https://github.com/block/trailblaze) | AI-driven interface testing that records its runs as replayable trails. |
| **Cloudflare** | [Agents](https://github.com/cloudflare/agents) | SDK for building and deploying agents on Cloudflare. |
| | [Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | Skill that audits a codebase in phases and has a second agent check each finding. |
| **HKUDS** | [AgentPilot](https://github.com/HKUDS/AgentPilot) | Uses a 9B strategy model to choose what a larger coding model should try next. |
| | [AI-Researcher](https://github.com/HKUDS/AI-Researcher) | Agents that carry out scientific research steps on their own. |
| | [AutoSwarm](https://github.com/HKUDS/AutoSwarm) | Connects several agents so that they share context and work together. |
| | [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Generates command-line interfaces that let agents operate existing software. |
| | [DeepCode](https://github.com/HKUDS/DeepCode) | Open agentic coding system with a harness and multi-agent orchestration. |
| | [DeepTutor](https://github.com/HKUDS/DeepTutor) | Personalized tutoring system. |
| | [LightRAG](https://github.com/HKUDS/LightRAG) | Open-source lightweight graph retrieval engine for low-cost GraphRAG. |
| | [Nanobot](https://github.com/HKUDS/nanobot) | Lightweight open-source personal agent with memory, scheduled tasks, and chat app connections. |
| | [OpenHarness](https://github.com/HKUDS/OpenHarness) | Open agent harness with a built-in personal agent. |
| | [Paper2Slides](https://github.com/HKUDS/Paper2Slides) | Turns a paper into a presentation. |
| | [RAG-Anything](https://github.com/HKUDS/RAG-Anything) | All-in-one RAG framework for documents with mixed content. |
| | [TokenWise](https://github.com/HKUDS/TokenWise) | Self-evolving context manager that aims to cut the tokens agents use. |
| | [VideoRAG](https://github.com/HKUDS/VideoRAG) | Lets you ask questions about your videos. |
| | [ViMax](https://github.com/HKUDS/ViMax) | Agents that act as director, screenwriter, and producer to generate video. |
| **Hugging Face** | [Candle](https://github.com/huggingface/candle) | Minimalist machine learning framework for Rust. |
| | [Diffusers](https://github.com/huggingface/diffusers) | Library of diffusion models for image, video, and audio. |
| | [Legion](https://github.com/huggingface/legion) | Runner by Hugging Face for swarms of collaborating agents on Harbor tasks, with each agent in its own container. |
| | [LeRobot](https://github.com/huggingface/lerobot) | Models, datasets, and tools for learning-based robotics. |
| | [Smolagents](https://github.com/huggingface/smolagents) | Lightweight code-first Python agent library from Hugging Face. |
| | [SmolSwarm](https://github.com/huggingface/smol-swarm) | Recipes by Hugging Face for training and evaluating multi-agent swarms with open models. |
| | [Tau](https://github.com/huggingface/tau) | Open-source Python-based coding agent reference implementation. |
| | [Transformers](https://github.com/huggingface/transformers) | Model library for text, vision, audio, and multimodal models. |
| | [Transformers.js](https://github.com/huggingface/transformers.js) | Runs models directly in the browser, with no server. |
| | [TRL](https://github.com/huggingface/trl) | Library for training language models with reinforcement learning. |
| **LangChain** | [Deep Agents](https://github.com/langchain-ai/deepagents) | Ready-made agent harness by LangChain. |
| | [LangChain](https://github.com/langchain-ai/langchain) | Open-source framework for building LLM applications, tools, and retrievers. |
| | [LangGraph](https://github.com/langchain-ai/langgraph) | Graph-based open-source framework for stateful, multi-agent workflows. |
| | [LangSmith](https://www.langchain.com/langsmith) | Managed platform for tracing, testing, and monitoring LLM apps. |
| | [Open SWE](https://github.com/langchain-ai/open-swe) | Open-source coding agent that works asynchronously. |
| | [OpenWiki](https://github.com/langchain-ai/openwiki) | CLI that writes a linked wiki about a codebase for agents and ties facts to their source. |
| **Model Context Protocol** | [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) | Standard for interfaces that MCP servers show inside chat apps. |
| | [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | Testing tool for MCP servers. |
| | [MCP Registry](https://github.com/modelcontextprotocol/registry) | Community registry of MCP servers. |
| | [MCP Servers](https://github.com/modelcontextprotocol/servers) | Reference MCP servers. |
| | [MCP Specification](https://github.com/modelcontextprotocol/modelcontextprotocol) | Specification and documentation of the protocol. |
| **Nous Research** | [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Open-source personal agent by Nous Research that remembers preferences and turns finished tasks into reusable skills. |
| | [Hermes Agent Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution) | Research toolkit that evolves the skills, tool descriptions, and prompts of Hermes Agent. |
| **OpenBMB** | [ChatDev](https://github.com/OpenBMB/ChatDev) | Multi-agent collaboration platform for software development. |
| | [MiniCPM](https://github.com/OpenBMB/MiniCPM) | Small language models for running on a device. |
| | [MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | Small model that sees, hears, and speaks. |
| | [UltraRAG](https://github.com/OpenBMB/UltraRAG) | Low-code framework for building RAG pipelines on MCP. |
| | [VoxCPM](https://github.com/OpenBMB/VoxCPM) | Open multilingual text-to-speech with voice design and cloning. |
| **Prime Intellect** | [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) | Open-source coding and research agent by Prime Intellect. |
| | [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) | Framework for training agents with reinforcement learning at scale. |
| | [Verifiers](https://github.com/PrimeIntellect-ai/verifiers) | Library for reinforcement learning environments and evaluations. |
| **Vercel** | [Agent Browser](https://github.com/vercel-labs/agent-browser) | Browser automation CLI for agents. |
| | [Agent Desktop](https://github.com/vercel-labs/agent-desktop) | Lets agents see and operate desktop apps through the accessibility tree instead of screenshots. |
| | [Agent Skills](https://github.com/vercel-labs/agent-skills) | Vercel's official collection of agent skills. |
| | [AI SDK](https://github.com/vercel/ai) | Open-source TypeScript toolkit for AI apps and agents. |
| | [deepsec](https://github.com/vercel-labs/deepsec) | Harness that uses coding agents to find vulnerabilities in a codebase. |
| | [v0](https://v0.app/) | Assistant that designs and builds full-stack web apps. |

## LLM APIs and Model Gateways

| Resource | Notes |
| --- | --- |
| [Groq](https://groq.com/) | Ultra-fast inference engine for open-weight models. |
| [LiteLLM](https://github.com/BerriAI/litellm) | Open-source API proxy for routing 100+ LLMs with unified input/output schemas. |
| [Tokedex](https://github.com/ArtificialAnalysis/tokedex) | Open-source gateway by Artificial Analysis that routes coding agents to models by benchmark results. |
| [OpenRouter](https://openrouter.ai/) | Unified API gateway accessing many models with routing, fallbacks, and price comparisons. |
| [Portkey](https://portkey.ai/) | AI gateway for routing, fallback strategy, and latency control, now sold as Prisma AIRS AI Gateway. |
| [Together AI](https://www.together.ai/) | Cloud platform for open model inference, fine-tuning, and serverless hosting. |

## Open Models and Reasoning Models

| Resource | Notes |
| --- | --- |
| [Amazon Ergo](https://aws.amazon.com/products/ergo/) | Open-weight mixture-of-experts model for coding and agents, with 1.1 trillion parameters. |
| [Chronos](https://github.com/amazon-science/chronos-forecasting) | Open pretrained models for time series forecasting. |
| [DeepSeek GitHub](https://github.com/deepseek-ai) | Repositories for the DeepSeek models, harness, and inference libraries. |
| [Gemma Models](https://github.com/google-deepmind/gemma) | Lightweight open-weight model family designed for local device execution. |
| [GLM GitHub](https://github.com/zai-org/GLM-5) | Open-weight model releases for reasoning and agentic tasks. |
| [gpt-oss](https://github.com/openai/gpt-oss) | Open-weight language models by OpenAI in 120B and 20B sizes. |
| [Hy4](https://github.com/Tencent-Hunyuan/Hy4) | Tencent's flagship open multimodal model. |
| [Hydra](https://github.com/perplexityai/hydra) | Open-weight model for single-agent and multi-agent web research, linked here through its Rust harness, also named Hydra. |
| [Inkling 2](https://thinkingmachines.ai/news/inkling-2-mini) | Open-weight models that loop their middle layers to reason more per token; the Mini runs on a laptop. |
| [Kimi K3.1 Pro](https://www.kimi.ai/blog/kimi-k3-1-pro) | Open-weight model with a one-million-token context for coding, 3D modeling, and finance. |
| [Llama Open Models](https://github.com/meta-llama/llama-models) | Meta's earlier open-weight model family for local use, fine-tuning, and cloud deployment. |
| [MiniCPM](https://github.com/OpenBMB/MiniCPM) | Small language models for running on a device. |
| [MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | Small model that sees, hears, and speaks. |
| [Mistral GitHub](https://github.com/mistralai) | Open-weight model repositories for dense and sparse mixture-of-experts models. |
| [Muse Spark Open](https://research.meta.ai/blog/muse-spark-open) | Large open-weight model with agent abilities, able to run on a high-end desktop. |
| [OLMo](https://github.com/allenai/OLMo-core) | Open model family with fully open training artifacts and code. |
| [Phi Models](https://github.com/microsoft/PhiCookBook) | Compact open model family optimized for local and edge execution. |
| [Poolside](https://github.com/poolsideai) | Open model platform and developer ecosystem for Laguna coding models. |
| [Qwen Open Weights](https://huggingface.co/Qwen) | Official open-weight releases, up to Qwen4, on Hugging Face. |
| [StarCoder2](https://github.com/bigcode-project/starcoder2) | Open code-focused LLM family. |
| [Mistral 5](https://mistral.ai/news/mistral-5) | Current model generation, released in Flash and Nano sizes. |
| [Muse Glimmer](https://research.meta.ai/blog/muse-glimmer-1-5) | 30B multimodal model built for coding and agents on a Mac or PC. |
| [Nemotron](https://www.nvidia.com/en-us/ai-data-science/foundation-models/nemotron/) | Family of open multimodal models for agents and reasoning. |

## Decision Models

Models that answer a fixed question with a choice, a score, and a confidence instead of writing text.

| Resource | Notes |
| --- | --- |
| [SenseNova-Decision](https://github.com/OpenSenseNova/SenseNova-Decision) | 4B open decision model for text, image, and video input. |
| [Gemini Decisions API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api) | Answers up to 1,000 yes/no, choice, or score questions about text, images, audio, video, or PDFs in one request. |
| [Jev](https://vercel.com/ai-gateway/models/typesafe-ai/jev) | Decision model by TypeSafe AI that returns typed, scored answers instead of text. |
| [OpenAI Decisions API](https://developers.openai.com/api/docs/guides/decisions) | Checks conditions, picks from fixed options, and scores text, images, and JSON against a rubric. |

## Local and Self-Hosted AI

| Resource | Notes |
| --- | --- |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Open-source desktop/server private AI app with RAG, agents, and multi-model support. |
| [Candle](https://github.com/huggingface/candle) | Minimalist machine learning framework for Rust. |
| [DeepInfer](https://github.com/deepseek-ai/DeepInfer) | Inference framework for serving DeepSeek models at large scale. |
| [Jan](https://github.com/janhq/jan) | Offline-first desktop AI assistant and local model manager. |
| [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) | Open-source framework for running language models on phones and edge devices. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Core C/C++ inference engine for CPU, GPU, and Apple Silicon. |
| [Llamafile](https://github.com/mozilla-ai/llamafile) | Executable single-file LLM distribution format by Mozilla. |
| [LocalAI](https://github.com/mudler/LocalAI) | OpenAI-compatible local inference server for CPU/GPU hardware. |
| [Ollama](https://github.com/ollama/ollama) | Local model runner with a simple CLI, REST API, and model library. |
| [SGLang](https://www.sglang.io/) | Open-source serving framework for language and multimodal models. |
| [TensorRT LLM](https://github.com/NVIDIA/TensorRT-LLM) | Python API for fast model inference on NVIDIA GPUs. |
| [Transformers.js](https://github.com/huggingface/transformers.js) | Runs models directly in the browser, with no server. |
| [Unsloth](https://github.com/unslothai/unsloth) | Runs and trains language and diffusion models on local hardware. |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput LLM serving engine for production local/cloud inference. |
| [LM Studio](https://lmstudio.ai/) | Free desktop app for discovering, downloading, and running local LLMs. |

## AI Chatbots and Multi-Model Interfaces

| Resource | Notes |
| --- | --- |
| [Berd](https://github.com/block/berd) | Open-source desktop app by Block for working with AI agents, built on the Goose backend. |
| [Cherry Studio](https://github.com/CherryHQ/cherry-studio) | Desktop workspace for chatting with many models and building agents. |
| [LibreChat](https://github.com/LibreChat-AI/LibreChat) | Open-source self-hosted multi-model chat interface with plugin support. |
| [Open WebUI](https://github.com/open-webui/open-webui) | Feature-rich self-hosted AI Web UI supporting local and remote models. |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Local-first open-source chat frontend for custom prompts, agents, and personas. |
| [ChatGPT](https://chatgpt.com/) | Flagship AI assistant with web browsing, files, voice, image generation, and deep research. |
| [Claude](https://claude.ai/) | Flagship long-context web assistant for writing, coding, document analysis, and artifacts. |
| [Gemini](https://gemini.google.com/) | Google's AI assistant for the web, phone, and desktop, connected to Workspace. |
| [Grok](https://grok.com/) | Realtime web-connected conversational model with vision and product features. |
| [Kimi Chat](https://www.kimi.com/) | Web and mobile assistant for the Kimi models. |
| [Perplexity](https://www.perplexity.ai/) | AI search engine and research assistant with cited web sources. |
| [Poe](https://poe.com/) | Multi-bot interface for testing and interacting with diverse AI models. |
| [Qwen Chat](https://chat.qwen.ai/) | Web chat assistant for the Qwen models. |
| [TypingMind](https://www.typingmind.com/) | BYOK web interface with prompt libraries, plugins, and custom model endpoints. |

## AI Coding and Developer Tools

### IDE and Editor Assistants

| Resource | Notes |
| --- | --- |
| [GitHub Copilot](https://github.com/features/copilot) | IDE code completion, chat, agent mode, and pull request assistance. |
| [Kiro](https://github.com/kirodotdev/Kiro) | Agentic IDE by Amazon that turns prompts into specs, with a companion CLI; the linked repository is its issue tracker. |
| [Zed](https://github.com/zed-industries/zed) | Open-source high-performance code editor with native AI assistant and agent mode. |
| [Amazon Q Developer](https://aws.amazon.com/q/developer/) | IDE assistant for coding, cloud, and security workflows. |
| [Antigravity](https://antigravity.google/) | Agentic AI coding platform and ecosystem available across CLI, Desktop, IDE extension, and SDK. |
| [Bolt](https://bolt.new/) | Builds websites and apps from a description. |
| [Cursor](https://cursor.com/) | AI-native IDE built around codebase-aware chat and multi-file edits. |
| [Devin Desktop](https://devin.ai/desktop) | Desktop app by Cognition for running local and cloud agents, formerly Windsurf. |
| [JetBrains AI](https://www.jetbrains.com/ai/) | Deep AI completion and chat integrated across JetBrains IDEs. |
| [Replit](https://replit.com/) | Platform where agents build and run apps under human direction. |
| [v0](https://v0.app/) | Assistant that designs and builds full-stack web apps. |

### Terminal and Autonomous Coding Agents

| Resource | Notes |
| --- | --- |
| [Aider](https://github.com/Aider-AI/aider) | Open-source Git-aware terminal pair programmer for multi-file code editing. |
| [Cline](https://github.com/cline/cline) | Open-source VS Code extension for file editing, terminal execution, and tool use. |
| [Codex CLI](https://github.com/openai/codex) | Command-line developer agent for automated code generation and codebase editing. |
| [CommandCode](https://github.com/CommandCodeAI/command-code) | Open-source agent CLI for command execution and refactoring. |
| [Crush](https://github.com/charmbracelet/crush) | Terminal-native interactive AI coding agent built with Charm CLI tools. |
| [DeepCode](https://github.com/HKUDS/DeepCode) | Open agentic coding system with a harness and multi-agent orchestration. |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | Open-source agent harness where everything, including the agent loop, is a plugin. |
| [Factory](https://github.com/Factory-AI/factory) | Development platform built around the Droid coding agent, available in the terminal, editors, and chat tools. |
| [Freebuff](https://github.com/CodebuffAI/freebuff) | Fast open-source agent for automated codebase editing, formerly CodeBuff. |
| [Freehand](https://github.com/microsoft/FreeHand) | Minimal open-source agent harness by Microsoft with one bash tool and model-managed context. |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Open-source terminal agent powered by Gemini for local developer workflows. |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | Official GitHub command-line assistant for Copilot workflows. |
| [Goose](https://github.com/aaif-goose/goose) | Open-source agent started at Block, now under the Agentic AI Foundation. |
| [Grok Build](https://github.com/xai-org/grok-build) | Open-source CLI build and coding agent powered by Grok. |
| [KiloCode](https://github.com/Kilo-Org/kilocode) | Open-source CLI agent for code execution and task automation. |
| [Kimi Code](https://github.com/MoonshotAI/kimi-code) | Open-source terminal agent for coding tasks. |
| [Kon](https://github.com/0xku/kon) | Open-source Python CLI coding agent for terminal pair programming. |
| [MiMo Code](https://github.com/XiaomiMiMo/MiMo-Code) | Open-source developer CLI agent by Xiaomi. |
| [Mini-SWE](https://github.com/SWE-agent/mini-swe-agent) | Minimalist open-source software engineering agent for issue resolution. |
| [MiniMax Code](https://github.com/MiniMax-AI/minimax-code) | Coding agent by MiniMax, focused on cost and attention limits. |
| [Mistral Vibe](https://github.com/mistralai/mistral-vibe) | Minimal command-line coding agent by Mistral; the Vibe name now also covers the former Le Chat. |
| [Oh My Pi (Omp)](https://github.com/can1357/oh-my-pi) | Open-source feature-expanded terminal coding agent frontend. |
| [Open SWE](https://github.com/langchain-ai/open-swe) | Open-source coding agent that works asynchronously. |
| [OpenCode](https://github.com/anomalyco/opencode) | Open-source CLI coding agent for codebase navigation and edits. |
| [OpenHands](https://github.com/OpenHands/OpenHands) | Open-source autonomous software engineering platform and agent. |
| [OpenInterpreter](https://github.com/openinterpreter/openinterpreter) | Open-source code interpreter running code locally in terminal. |
| [OpenSquilla](https://github.com/TokenRhythm/opensquilla) | Open-source coding agent featuring multi-provider smart cost routing. |
| [Pi](https://github.com/earendil-works/pi) | Open-source terminal coding agent with skills, prompt templates, and a TypeScript SDK. |
| [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) | Open-source coding and research agent by Prime Intellect. |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | Open-source Qwen-powered terminal coding assistant. |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Open-source agent system for resolving real GitHub software engineering issues. |
| [Tau](https://github.com/huggingface/tau) | Open-source Python-based coding agent reference implementation. |
| [TmuxAI](https://github.com/alvinunreal/tmuxai) | Open-source Tmux-integrated terminal AI pair assistant. |
| [Warp](https://github.com/warpdotdev/warp) | AI-integrated terminal built for developer productivity. |
| [ZCode](https://github.com/zai-org/ZCode) | Coding agent harness by Z.ai. |
| [Amp](https://ampcode.com/) | Coding agent and development environment for teams. |
| [Claude Code](https://www.anthropic.com/claude-code) | Terminal-first autonomous coding agent for direct project edits. |
| [Devin](https://devin.ai/) | Autonomous coding agent by Cognition that runs in parallel in the cloud. |

### Coding Agent Managers

Apps that launch, control and review several separate coding agents, such as Claude Code and Codex, from one interface.
They drive other agents instead of being one.

| Resource | Notes |
| --- | --- |
| [AutoSwarm](https://github.com/HKUDS/AutoSwarm) | Connects several agents so that they share context and work together. |
| [CC Switch](https://github.com/farion1231/cc-switch) | Desktop app for managing Claude Code, Codex, OpenCode, and other coding agents. |
| [Kiro Crew](https://kiro.dev/crew) | Open-source persistent workspace that remembers context and coordinates agents across tools. |
| [Orca](https://github.com/stablyai/orca) | Open-source desktop and mobile app that runs several coding agents in parallel Git worktrees, locally or on remote machines. |
| [PandaCode](https://github.com/aicodeking/pandacode) | Source-available desktop workspace that runs installed coding CLIs side by side with Git, a terminal, and a browser. |
| [Symphony](https://github.com/openai/symphony) | Turns project work into separate autonomous runs, so teams manage work instead of supervising agents. |
| [T3 Code](https://github.com/pingdotgg/t3code) | Open-source desktop, web, and phone interface for controlling the coding agents installed on your machine. |
| [Traycer](https://github.com/traycerai/traycer) | Open-source desktop app that runs existing coding agents in parallel and lets them message each other. |

### Code Review

| Resource | Notes |
| --- | --- |
| [Open Code Review](https://github.com/alibaba/open-code-review) | Open-source code review tool that combines fixed rules with a model. |
| [PR-Agent](https://github.com/The-PR-Agent/pr-agent) | Open-source AI pull request reviewer, doc generator, and code improver. |
| [Claude Code Review](https://claude.com/product/code-review) | Agents that review GitHub pull requests, verify what they find, and rank it by severity. |
| [Claude Ship](https://claude.com/product/claude-ship) | Reviews pull requests, pushes fixes, and applies a team's approval policy. |
| [Qodo](https://www.qodo.ai/) | Code quality, test generation, and review platform for AI workflows. |

## Agent Frameworks and Orchestration

| Resource | Notes |
| --- | --- |
| [Agent Lightning](https://github.com/microsoft/agent-lightning) | Trainer that improves existing agents with reinforcement learning and other methods. |
| [AgentPilot](https://github.com/HKUDS/AgentPilot) | Uses a 9B strategy model to choose what a larger coding model should try next. |
| [AI SDK](https://github.com/vercel/ai) | Open-source TypeScript toolkit for AI apps and agents. |
| [Antigravity SDK](https://github.com/google-antigravity/antigravity-sdk-python) | Python library for building agents on the Antigravity harness. |
| [ChatDev](https://github.com/OpenBMB/ChatDev) | Multi-agent collaboration platform for software development. |
| [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | Python SDK for building agents on the Claude Code harness. |
| [Cloudflare Agents](https://github.com/cloudflare/agents) | SDK for building and deploying agents on Cloudflare. |
| [CrewAI](https://github.com/crewaiinc/crewai) | Multi-agent role-playing orchestration framework. |
| [Deep Agents](https://github.com/langchain-ai/deepagents) | Ready-made agent harness by LangChain. |
| [DeerFlow](https://github.com/bytedance/deer-flow) | Open-source harness for long research, coding, and creation tasks with sandboxes and subagents. |
| [DSPy](https://github.com/stanfordnlp/dspy) | Open-source framework for optimizing LM prompts and pipeline weights. |
| [Google ADK](https://github.com/google/adk-python) | Open-source agent development kit for Gemini workflows. |
| [Haystack](https://github.com/deepset-ai/haystack) | Production open-source pipeline framework for RAG and agent search. |
| [LangChain](https://github.com/langchain-ai/langchain) | Open-source framework for building LLM applications, tools, and retrievers. |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Graph-based open-source framework for stateful, multi-agent workflows. |
| [Legion](https://github.com/huggingface/legion) | Runner by Hugging Face for swarms of collaborating agents on Harbor tasks, with each agent in its own container. |
| [Letta](https://github.com/letta-ai/letta) | Stateful agent framework with long-term memory management. |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Data-centric open-source framework for RAG, memory, and indexing. |
| [Mastra](https://github.com/mastra-ai/mastra) | TypeScript agent framework for workflows, memory, and integrations. |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | Multi-agent framework modeling software role workflows. |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Framework for building, orchestrating, and deploying agents and multi-agent workflows. |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Python agent framework with handoffs, guardrails, and tracing. |
| [OpenHarness](https://github.com/HKUDS/OpenHarness) | Open agent harness with a built-in personal agent. |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) | Open-source multi-agent framework for automated task orchestration. |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | Type-safe Python agent framework built on Pydantic. |
| [Rasa](https://github.com/RasaHQ/rasa) | Open-source conversational assistant framework, now in maintenance mode. |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Enterprise agent SDK for C#, Python, and Java. |
| [Smolagents](https://github.com/huggingface/smolagents) | Lightweight code-first Python agent library from Hugging Face. |
| [SmolSwarm](https://github.com/huggingface/smol-swarm) | Recipes by Hugging Face for training and evaluating multi-agent swarms with open models. |
| [Strands Agents](https://github.com/strands-agents/harness-sdk) | Open-source SDK for building and controlling an agent harness in Python and TypeScript. |
| [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) | Hosted agent harness for long-running and asynchronous work. |

## Personal and Always-On Agents

Assistants that belong to one person, remember context, and keep working in the background across that person's apps and devices.

| Resource | Notes |
| --- | --- |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Open-source personal agent by Nous Research that remembers preferences and turns finished tasks into reusable skills. |
| [Infinitary](https://github.com/infinitary-labs/infinitary-apps) | Open-source desktop app where one lead agent plans your work, hands tasks to other agents, and runs schedules. |
| [Nanobot](https://github.com/HKUDS/nanobot) | Lightweight open-source personal agent with memory, scheduled tasks, and chat app connections. |
| [OpenClaw](https://github.com/openclaw/openclaw) | Open-source personal assistant that runs on your own computer and answers in your existing chat apps. |
| [Claude Duet](https://claude.com/product/claude-duet) | Proactive agent by Anthropic that watches connected apps, sends briefs, and picks up tasks. |
| [Dots](https://chatgpt.com/dots) | Personal agents by OpenAI inside ChatGPT, each with its own cloud computer and memory. |
| [Gemini Spark](https://gemini.google/overview/productivity/) | Background agent by Google for tasks across Workspace and connected apps, now called Tasks in Gemini. |
| [Grok Bot](https://x.ai/bot) | Always-on agents that work in your tools from their own cloud computer. |
| [Muse](https://muse.ai) | Personal agent by Meta for goals and everyday tasks. |

## Shared Workspaces for People and Agents

Shared rooms, channels, task boards, or org charts where people and AI agents work together as teammates.

| Resource | Notes |
| --- | --- |
| [Buzz](https://github.com/block/buzz) | Open-source, self-hostable team workspace by Block where people and agents share the same rooms and event log. |
| [LobeHub](https://github.com/lobehub/lobehub) | Self-hostable agent platform, formerly LobeChat, that adds AI agents to a team's existing chat apps. |
| [Paperclip](https://github.com/paperclipai/paperclip) | Open-source server and dashboard for managing a team of AI agents through tasks, org charts, budgets, and approvals. |
| [Switch](https://github.com/sandbox-quantum/switch) | Open-source rooms for people and agents in Slack, Teams, Discord, Telegram, and Mattermost, self-hosted or in the cloud. |
| [ChatGPT Space](https://chatgpt.com/features/space) | Shared documents that people and ChatGPT write and revise together. |

## Agent Skills and Plugins

| Resource | Notes |
| --- | --- |
| [Abide](https://github.com/coldteadotai/abide) | Hooks that flag coding-agent edits against rules in `AGENTS.md` and `CLAUDE.md` using the hosted Jev model. |
| [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills) | Engineering skills for coding agents. |
| [Anthropic Skills](https://github.com/anthropics/skills) | Anthropic's public repository of Agent Skills. |
| [Claude Plugins](https://github.com/anthropics/claude-plugins-official) | Official directory of Claude Code plugins. |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Generates command-line interfaces that let agents operate existing software. |
| [Context7](https://github.com/upstash/context7) | Gives agents up-to-date library documentation. |
| [Emil Kowalski's Skills](https://github.com/emilkowalski/skills) | Skills for designers and engineers. |
| [Gemini Skills](https://github.com/google-gemini/gemini-skills) | Official skills for the Gemini API, SDK, and model use. |
| [gstack](https://github.com/garrytan/gstack) | Review, QA, and a guard against destructive commands for coding agents. |
| [Honey for Devs](https://github.com/Green-PT/honey-for-devs) | Token optimization and anti-verbosity skill designed to eliminate conversational filler and enforce compact execution. |
| [Humanizer](https://github.com/blader/humanizer) | Skill that removes signs of AI-generated writing. |
| [I Have ADHD](https://github.com/ayghri/i-have-adhd) | Cognitive load reduction skill structuring outputs into action-first numbered steps with time estimates. |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary for coding agents, with critique and audit commands. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Open-source agent skill collection for TDD, debugging, code review, and domain modeling. |
| [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) | Standard for interfaces that MCP servers show inside chat apps. |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | Testing tool for MCP servers. |
| [MCP Registry](https://github.com/modelcontextprotocol/registry) | Community registry of MCP servers. |
| [MCP Servers](https://github.com/modelcontextprotocol/servers) | Reference MCP servers. |
| [mcpc](https://github.com/apify/mcpc) | CLI client for inspecting MCP servers and calling their tools over stdio or HTTP. |
| [MiniMax Skills](https://github.com/MiniMax-AI/skills) | Skills for frontend, full-stack, mobile, and shader work. |
| [OpenAI Skills](https://github.com/openai/skills) | Skills catalog for Codex. |
| [pi-pstack skills](https://github.com/kkgogogo17/pi-pstack/tree/main/skills) | Open-source skill pack for the Pi coding agent stack. |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | Deep-first workflow focusing on rigorous planning, verification maintenance, unslop code cleaning, and parallelized execution. |
| [SenseNova-Skills](https://github.com/OpenSenseNova/SenseNova-Skills) | Skills for building office assistants and productivity workflows. |
| [Superpowers](https://github.com/obra/superpowers) | Skills framework and development method for coding agents. |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | Skills that push agents past generic pages with art direction and a browser check. |
| [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) | Vercel's official collection of agent skills. |
| [Peon Ping](https://www.peonping.com/) | Audio alerts when a coding agent finishes or requests approval. |
| [RTK](https://www.rtk-ai.app/) | CLI that filters verbose command output before it reaches a coding agent's context. |

## Workflows and Best Practices

Methods, formats, and guides for getting reliable work out of agents.

| Resource | Notes |
| --- | --- |
| [Agent Skills Specification](https://github.com/agentskills/agentskills) | Specification and documentation of the Agent Skills format. |
| [Agent Task Queue](https://github.com/block/agent-task-queue) | Local queue that stops several agents from running heavy builds and tests at the same time. |
| [claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Community collection of Claude Code practices. |
| [Context Rot Lab](https://github.com/PromtEngineer/context-rot-lab) | Small test harness for the ways a full context misleads coding agents, with hidden tests. |
| [DESIGN.md](https://github.com/google-labs-code/design.md) | File format that describes a visual identity to coding agents, with a checker for tokens and contrast. |
| [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) | Plugin where one agent drafts a specification with full context and fresh agents review it without that context. |
| [OpenWiki](https://github.com/langchain-ai/openwiki) | CLI that writes a linked wiki about a codebase for agents and ties facts to their source. |
| [Planning with Files](https://github.com/OthmanAdi/planning-with-files) | Skill that keeps the plan in Markdown, so work resumes after a context reset. |
| [Spec Kit](https://github.com/github/spec-kit) | GitHub's toolkit for writing a specification before the code. |
| [Worktrunk](https://github.com/max-sixty/worktrunk) | CLI for Git worktrees, made for running agents in parallel. |
| [Automating Eval Design](https://claude.dev/blog/automating-eval-design-and-hillclimbing) | How to design evaluations and improve against them without fooling yourself. |
| [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) | Official guide: tell the agent what it cannot see, give it a check to run, and enforce hard rules. |
| [Folding Subagents](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) | When one agent with skills beats a group of subagents, and when it does not. |
| [How the Claude Code Team Reviews Code](https://claude.dev/blog/solving-code-review-at-anthropic) | Layered checks before and after a pull request, with people reading only the risky parts. |
| [Prompt Caching Lessons](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything) | What keeps a long agent session cheap, and what breaks the cache. |
| [Rethinking Claude Code Best Practices](https://claude.dev/blog/rethinking-claude-code-best-practices) | Setup for long unattended sessions: fewer instructions, deny rules, sandboxes, and checks that must pass. |
| [Unhobbling Agent Harnesses](https://claude.dev/blog/unhobbling-agent-harnesses) | Harness habits that once helped and now only add cost. |

## LLM Applications, Workflow Nodes, and Templates

| Resource | Notes |
| --- | --- |
| [AI-Researcher](https://github.com/HKUDS/AI-Researcher) | Agents that carry out scientific research steps on their own. |
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Curated collection of open-source agent, RAG, and voice application templates. |
| [DeepTutor](https://github.com/HKUDS/DeepTutor) | Personalized tutoring system. |
| [Dify](https://github.com/langgenius/dify) | Open-source application platform for orchestrating LLMs, agents, and RAG. |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Autonomous open-source agent for web research and synthesis. |
| [Langflow](https://github.com/langflow-ai/langflow) | Visual canvas framework for constructing LangChain/LangGraph flows. |
| [Paper2Slides](https://github.com/HKUDS/Paper2Slides) | Turns a paper into a presentation. |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Agents that automate research and development steps for data and models. |
| [STORM](https://github.com/stanford-oval/storm) | Stanford research project for automated deep-dive report generation. |

## Browser, Desktop, and Workflow Agents

### Browser and Computer Use

| Resource | Notes |
| --- | --- |
| [Agent Browser](https://github.com/vercel-labs/agent-browser) | Browser automation CLI for agents. |
| [Agent Desktop](https://github.com/vercel-labs/agent-desktop) | Lets agents see and operate desktop apps through the accessibility tree instead of screenshots. |
| [Agent S](https://github.com/simular-ai/Agent-S) | Open-source desktop computer GUI interaction framework. |
| [Browser Use](https://github.com/browser-use/browser-use) | Open-source Web automation framework driven by LLMs. |
| [BrowserSkill](https://github.com/Tencent/BrowserSkill) | CLI and extension that let agents use your logged-in browser without interrupting you. |
| [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Lets coding agents inspect and debug a live Chrome browser. |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Open-source web crawler designed for LLM extraction pipelines. |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Open-source API turning web pages into clean LLM Markdown. |
| [Jina Reader](https://github.com/jina-ai/reader) | Open-source URL reader converting HTML to structured LLM context. |
| [Magentic-UI](https://github.com/microsoft/magentic-ui) | Experimental agent that works across the browser and local files. |
| [NOCA](https://github.com/NVIDIA/NOCA) | Open computer-use agent and CLI for desktop, browser, and terminal work. |
| [Open Computer Use](https://github.com/QwenLM/open-computer-use) | MCP service that lets any agent control macOS, Linux, and Windows apps. |
| [Page Agent](https://github.com/alibaba/page-agent) | JavaScript agent that controls a web page from inside it with natural language. |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Open-source Model Context Protocol server for Playwright browser automation. |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | Open-source vision-driven browser automation agent. |
| [Stagehand](https://github.com/browserbase/stagehand) | Open-source Playwright-based browser agent framework. |
| [UFO](https://github.com/microsoft/UFO) | Agent framework for operating apps across devices. |
| [Browserbase](https://www.browserbase.com/) | Cloud browser environment for executing web agent operations. |
| [Skydive](https://openai.com/index/meet-skydive) | Lets ChatGPT see and operate a Mac in real time, guided by typing or voice. |

### Workflow Automation

| Resource | Notes |
| --- | --- |
| [Activepieces](https://github.com/activepieces/activepieces) | Open-source workflow automation platform with AI app integrations. |
| [n8n](https://github.com/n8n-io/n8n) | Fair-code/open-source node workflow platform with native AI nodes. |
| [Temporal](https://github.com/temporalio/temporal) | Open-source durable execution engine for long-running workflows and agents. |
| [Trigger.dev](https://github.com/triggerdotdev/trigger.dev) | Open-source background job system for serverless AI apps. |
| [Make](https://www.make.com/) | Visual automation builder supporting AI integrations. |
| [Pipedream](https://pipedream.com/) | Developer event-driven workflow automation platform. |
| [Zapier AI](https://zapier.com/ai) | Natural language workflow builder and multi-app automation platform. |

## Image Generation and Visual Design

| Resource | Notes |
| --- | --- |
| [Civitai](https://civitai.com/) | Model share community for open-weight LoRAs and checkpoints. |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Open-source node-based pipeline interface for diffusion models. |
| [Diffusers](https://github.com/huggingface/diffusers) | Library of diffusion models for image, video, and audio. |
| [FLUX](https://github.com/black-forest-labs/flux) | Open-weight and API image generation models by Black Forest Labs. |
| [Open Design](https://github.com/nexu-io/open-design) | Local-first design workspace for agents, covering prototypes, sites, and presentations. |
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image-2.1) | Open-source image generation model. |
| [SAM 3](https://github.com/facebookresearch/sam3) | Segment Anything Model 3, for finding and separating objects in images and video. |
| [Stable Diffusion](https://github.com/Stability-AI/generative-models) | Open-weight image generation model ecosystem and architecture. |
| [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | Model that turns images into SVG drawings. |
| [Claude Design](https://claude.com/product/design) | Turns a description into on-brand visuals and prototypes that can be refined and handed off. |
| [Ideogram](https://ideogram.ai/) | Image generation tool specialized in typography and graphic text. |
| [Leonardo AI](https://leonardo.ai/) | Generative image suite for game design and visual art. |
| [Midjourney](https://www.midjourney.com/) | Commercial image generation model known for high aesthetic quality. |
| [Nano Banana](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3) | Image model for precise edits, transparent backgrounds, and consistent multi-turn changes. |
| [OpenAI Images 2.6](https://openai.com/index/introducing-images-2-6) | Image generation and editing with GIF creation, in ChatGPT, Codex, and the API. |
| [PhotoRoom](https://www.photoroom.com/) | E-commerce photo background generation and editing. |
| [Recraft](https://www.recraft.ai/) | Design-focused vector, icon, and brand asset generation platform. |
| [Stitch](https://stitch.google.com/) | Generates web and mobile interface designs from a description. |

## Video Generation and Visual Media

| Resource | Notes |
| --- | --- |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Open-source high-resolution video generation model. |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Video rendering engine for HTML compositions that agents can edit and render from code. |
| [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) | Video generation model with a bundled prompt-writing skill. |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Agent-driven system that turns plain instructions into complete videos. |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Turns a reference video into editable motion graphics. |
| [ViMax](https://github.com/HKUDS/ViMax) | Agents that act as director, screenwriter, and producer to generate video. |
| [Wan](https://github.com/Wan-Video/Wan2.2) | Open video generation models. |
| [Dreamina](https://dreamina.capcut.com) | Creative suite for video, images, short dramas, and audio. |
| [FLUX Video](https://bfl.ai/blog/flux-3-1-video) | Video generation from combined image, clip, and audio references. |
| [Gemini Omni](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash) | Model family that generates and edits short video through the Gemini API. |
| [Google Flow](https://flow.google.com/) | Google's creative studio for video, images, music, and custom tools. |
| [Grok Imagine](https://grok.com/imagine) | Creates and edits images and turns them into video. |
| [Higgsfield](https://higgsfield.ai/) | Creative suite that brings several image and video models together. |
| [Kling AI](https://kling.ai/) | Text and image-to-video generation tool. |
| [Luma Dream Machine](https://lumalabs.ai/dream-machine) | Generative video and 3D-adjacent visual generation engine. |
| [Pika](https://pika.art/) | Video creation and prompt animation platform. |
| [PixVerse](https://pixverse.ai/) | Video generation and real-time world models. |
| [Runway](https://runwayml.com/) | Creative video synthesis and generative camera control platform. |
| [Seedance](https://seed.bytedance.com/en/seedance) | Video generation model family. |

## Audio and Music Generation

| Resource | Notes |
| --- | --- |
| [AudioCraft](https://github.com/facebookresearch/audiocraft) | Open-source deep learning framework for audio and music generation. |
| [MiniMax Music 3](https://github.com/MiniMax-AI/MiniMax-Music3) | Open model that creates complete songs of up to five minutes from lyrics and a description. |
| [ElevenLabs Music](https://elevenlabs.io/music) | Music generator for songs, instrumentals, and lyrics. |
| [Lyria](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4) | Music model in Google Flow Music, with audio references and stem editing. |
| [Stable Audio](https://www.stableaudio.com/) | Music and sound effect generator by Stability AI. |
| [Suno](https://suno.com/) | AI music generator creating full songs with lyrics and vocals. |
| [Udio](https://www.udio.com/) | High-fidelity generative music studio. |

## Voice and Speech AI

| Resource | Notes |
| --- | --- |
| [Cohere Transcribe](https://cohere.com/blog/transcribe-2) | Open-weight speech recognition with a small Nano model and word-level timestamps. |
| [CosyVoice](https://github.com/QwenAudio/CosyVoice) | Multilingual voice generation model with training and deployment code. |
| [IndexTTS](https://github.com/index-tts/index-tts) | Controllable zero-shot text-to-speech system. |
| [KittenTTS](https://github.com/KittenML/KittenTTS) | Small open-source speech models. |
| [LiveKit Agents](https://github.com/livekit/agents) | Open-source framework for building realtime voice and video AI agents. |
| [Murmur](https://github.com/letsgetrusty/Murmur) | On-device dictation, text cleanup, and read-aloud for Apple Silicon Macs. |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | Open-source framework for real-time multimodal and voice agents. |
| [VibeVoice](https://github.com/microsoft/VibeVoice) | Open-source voice models. |
| [VoxCPM](https://github.com/OpenBMB/VoxCPM) | Open multilingual text-to-speech with voice design and cloning. |
| [Whisper](https://github.com/openai/whisper) | Open-source speech recognition model. |
| [AssemblyAI](https://www.assemblyai.com/) | Speech recognition API with transcript analysis and intelligence. |
| [Deepgram](https://deepgram.com/) | Realtime speech-to-text and text-to-speech API. |
| [ElevenLabs](https://elevenlabs.io/) | Synthetic voice generation, voice clone, and conversational agent API. |
| [Fish Audio](https://fish.audio/live3) | Full-duplex voice model for agents, alongside directable text-to-speech. |
| [Gemini Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1) | Full-duplex audio and video conversation models for apps and voice agents. |
| [Gemini Transcribe](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1) | Speech-to-text with streaming, long batch audio, and custom vocabulary. |
| [GPT-Live](https://openai.com/index/introducing-gpt-live-1-2) | Full-duplex voice and video model that sees what you share while it listens and answers. |
| [MAI Models](https://microsoft.ai/models) | Microsoft's own models for speech, voice, and images. |
| [Vapi](https://vapi.ai/) | Low-latency orchestration API for voice assistants. |

## 3D Asset Generation

| Resource | Notes |
| --- | --- |
| [Hunyuan3D](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Turns images into 3D assets with production-ready materials. |
| [Meshy](https://www.meshy.ai/) | Text/image to textured 3D asset generation tool. |
| [Tripo AI](https://www.tripo3d.ai/) | Fast 3D model draft generator from prompts or images. |

## World Models and Robotics

| Resource | Notes |
| --- | --- |
| [HY-World](https://github.com/Tencent-Hunyuan/HY-World-2.0) | World model for reconstructing, generating, and simulating 3D worlds. |
| [LeRobot](https://github.com/huggingface/lerobot) | Models, datasets, and tools for learning-based robotics. |
| [NVIDIA Cosmos](https://github.com/NVIDIA/cosmos) | Open platform of world models, datasets, and tools for physical AI. |
| [Genie 4](https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation) | World model by Google DeepMind that generates interactive environments. |
| [World Labs](https://worldlabs.ai/) | Models that perceive, generate, and interact with 3D worlds. |

## RAG, Search, and Context Infrastructure

### Web Search and External Retrieval

| Resource | Notes |
| --- | --- |
| [Brave Search API](https://brave.com/search/api/) | Privacy-focused web index search API for agents and RAG. |
| [Exa](https://exa.ai/) | Neural embeddings-based search engine for semantic retrieval. |
| [SerpAPI](https://serpapi.com/) | Search engine result parser API for Google, Bing, and web engines. |
| [Tavily](https://www.tavily.com/) | Search API tailored for agentic workflows and automated retrieval. |

### Vector Databases

| Resource | Notes |
| --- | --- |
| [Chroma](https://github.com/chroma-core/chroma) | Developer-friendly open-source vector database for Python and JS. |
| [Faiss](https://github.com/facebookresearch/faiss) | Open-source library for similarity search and clustering of dense vectors. |
| [Milvus](https://github.com/milvus-io/milvus) | Open-source cloud-native vector database for massive scale. |
| [pgvector](https://github.com/pgvector/pgvector) | Open-source vector similarity search extension for PostgreSQL. |
| [Qdrant](https://github.com/qdrant/qdrant) | High-performance open-source vector search engine built in Rust. |
| [Weaviate](https://github.com/weaviate/weaviate) | Open-source vector database with hybrid keyword and vector search. |
| [zvec](https://github.com/alibaba/zvec) | Lightweight vector database that runs inside the application process. |
| [Pinecone](https://www.pinecone.io/) | Managed cloud vector database for production RAG systems. |
| [Qdrant Edge](https://qdrant.tech/documentation/edge/) | Embedded vector search that runs inside the application process without a database server. |

### Graph RAG and Knowledge Graph Retrieval

| Resource | Notes |
| --- | --- |
| [ActiveGraph](https://github.com/yoheinakajima/activegraph) | Open-source dynamic graph runtime for agent knowledge stores. |
| [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | Local graph of code, docs, and infrastructure that agents query over MCP. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Open-source GraphRAG engine specialized for codebase structural context. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Open-source GraphRAG knowledge graph construction framework. |
| [GraphRAG](https://github.com/microsoft/graphrag) | Open-source Graph-based RAG extraction and reasoning engine. |
| [LightRAG](https://github.com/HKUDS/LightRAG) | Open-source lightweight graph retrieval engine for low-cost GraphRAG. |
| [Potpie](https://github.com/potpie-ai/potpie) | Open-source CLI that builds a local context graph of a codebase for coding agents to query. |

### Agent Memory Systems

| Resource | Notes |
| --- | --- |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Captures what an agent did, compresses it, and brings it back in later sessions. |
| [Cognee](https://github.com/topoteretes/cognee) | Open-source memory and graph pipeline for AI app context. |
| [Hindsight](https://github.com/hindsightai/hindsight) | Agent memory service that retrieves past information and synthesizes answers across stored memories. |
| [Hy-Memory](https://github.com/Tencent-Hunyuan/Hy-Memory) | Memory engine and Python SDK for agents. |
| [Mem0](https://github.com/mem0ai/mem0) | Open-source personalized memory layer for AI agents. |
| [Supermemory](https://github.com/supermemoryai/supermemory) | Memory and context engine that can run fully locally. |
| [Zep](https://github.com/getzep/zep) | Open-source long-term memory engine and graph store for agents. |

### Document Ingestion and RAG Processing

| Resource | Notes |
| --- | --- |
| [Docling](https://github.com/docling-project/docling) | Open-source document processing tool for PDF, DOCX, and images. |
| [GLM-OCR](https://github.com/zai-org/GLM-OCR) | Open OCR model for documents. |
| [LangExtract](https://github.com/google/langextract) | Python library that extracts structured data from text and links each item to its place in the source. |
| [MarkItDown](https://github.com/microsoft/markitdown) | Python tool that converts files and office documents to Markdown. |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | OCR toolkit that turns PDFs and images into structured data. |
| [QMD](https://github.com/tobi/qmd) | Local Markdown index with keyword search, semantic retrieval, and reranking for notes and docs. |
| [Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | Open OCR model for parsing long documents in one pass. |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | Open-source document parsing library for RAG data preparation. |
| [LightOnOCR-2-1B](https://huggingface.co/lightonai/LightOnOCR-2-1B) | 1B-parameter OCR model for extracting text in reading order from scans and document images. |

### Full-Stack RAG Engines and Systems

| Resource | Notes |
| --- | --- |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | Document index that retrieves by reasoning over structure instead of vectors. |
| [PrivateGPT](https://github.com/zylon-ai/private-gpt) | Local, privacy-first open-source document Q&A application. |
| [Quivr](https://github.com/The-Vibe-Company/quivr) | Open-source second-brain and knowledge base app powered by RAG. |
| [RAG-Anything](https://github.com/HKUDS/RAG-Anything) | All-in-one RAG framework for documents with mixed content. |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Deep document understanding RAG engine with workflow capabilities. |
| [UltraRAG](https://github.com/OpenBMB/UltraRAG) | Low-code framework for building RAG pipelines on MCP. |
| [VideoRAG](https://github.com/HKUDS/VideoRAG) | Lets you ask questions about your videos. |
| [WeKnora](https://github.com/Tencent/WeKnora) | Knowledge platform that turns raw documents into a searchable, question-answering base. |
| [Gemini Notebook](https://notebook.google/) | Research assistant that answers from your own sources and makes audio overviews and sites, formerly NotebookLM. |

## Evaluation and Observability

| Resource | Notes |
| --- | --- |
| [AgentSight](https://github.com/eunomia-bpf/agentsight) | Observes agents at the system level, without changing them. |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Open-source AI tracing and evaluation platform. |
| [ccusage](https://github.com/ccusage/ccusage) | CLI that reports token use and cost from local coding agent logs. |
| [claude-devtools](https://github.com/matt1398/claude-devtools) | Shows Claude Code session logs, tool calls, token use, and subagents in a visual app. |
| [Harbor](https://github.com/harbor-framework/harbor) | Framework for evaluating and improving agents in sandboxes. |
| [Langfuse](https://github.com/langfuse/langfuse) | Open-source LLM observability, prompt management, and evals. |
| [OpenLLMetry](https://github.com/traceloop/openllmetry) | Observability for LLM apps, based on OpenTelemetry. |
| [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) | Records, replays, and forks agent runs for debugging. |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Open-source CLI for testing prompts, security evals, and red-teaming. |
| [Ragas](https://github.com/vibrantlabsai/ragas) | Open-source evaluation framework for RAG architecture pipelines. |
| [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | Tests agent skills and plugins for quality, security, and harness compatibility. |
| [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Cuts the cost of coding agents by learning from past sessions in a repository. |
| [TokenWise](https://github.com/HKUDS/TokenWise) | Self-evolving context manager that aims to cut the tokens agents use. |
| [tokscale](https://github.com/junhoyeo/tokscale) | Tracks token use across coding agents from the terminal. |
| [Trailblaze](https://github.com/block/trailblaze) | AI-driven interface testing that records its runs as replayable trails. |
| [TUI Test](https://github.com/microsoft/tui-test) | Controls, records, and tests terminal apps, for people and agents. |
| [Verifiers](https://github.com/PrimeIntellect-ai/verifiers) | Library for reinforcement learning environments and evaluations. |
| [Braintrust](https://www.braintrust.dev/) | Enterprise-ready evaluation platform for prompt and app testing. |
| [Helicone](https://www.helicone.ai/) | LLM gateway for logging, caching, and cost monitoring. |
| [LangSmith](https://www.langchain.com/langsmith) | Managed platform for tracing, testing, and monitoring LLM apps. |

## Security for AI and Agents

Tools that check code, skills, and packages, or that limit and watch what agents do.
Test only systems you own or may test.

| Resource | Notes |
| --- | --- |
| [AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) | Red-teaming platform that scans agents, skills, MCP servers, and AI infrastructure. |
| [Bumblebee](https://github.com/perplexityai/bumblebee) | Read-only scanner for the packages, extensions, and tools installed on a developer's computer. |
| [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | Skill that audits a codebase in phases and has a second agent check each finding. |
| [Codex Security](https://github.com/openai/codex-security) | CLI and TypeScript SDK that finds, validates, and fixes security vulnerabilities. |
| [deepsec](https://github.com/vercel-labs/deepsec) | Harness that uses coding agents to find vulnerabilities in a codebase. |
| [garak](https://github.com/NVIDIA/garak) | Vulnerability scanner for language models. |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Finds secrets committed to a repository. |
| [Numbat](https://github.com/perplexityai/numbat) | Shows what AI agents do on a computer, with on-device detection and optional blocking. |
| [Safe Chain](https://github.com/AikidoSec/safe-chain) | Blocks malicious packages installed through npm, pnpm, yarn, pip, uv, and similar tools. |
| [Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) | Lightweight tool that limits the file and network access of any process, without a container. |
| [Shannon](https://github.com/KeygraphHQ/shannon) | AI penetration tester that reads the source code and runs real exploits against web apps you own. |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) | Security scanner that looks for malicious patterns and prompt injection in agent skills. |
| [Strix](https://github.com/usestrix/strix) | Open-source AI penetration testing tool that finds and fixes app vulnerabilities. |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Skills for security research, vulnerability detection, and audits. |
| [Claude Security](https://claude.com/product/claude-security) | Scans a codebase, validates the findings, and recommends patches; in beta for Enterprise. |

## Infrastructure, Deployment, and MLOps

| Resource | Notes |
| --- | --- |
| [Agent Substrate](https://github.com/agent-substrate/substrate) | Open-source system that hosts agents at scale and snapshots them while idle. |
| [AWS Infinity](https://aws.amazon.com/blogs/opensource/introducing-infinity-a-runtime-for-extreme-agent-concurrency) | Open-source runtime for running very large numbers of agents that spend most of their time waiting on tools. |
| [BentoML](https://github.com/bentoml/BentoML) | Open-source framework for building and serving AI applications. |
| [KServe](https://github.com/kserve/kserve) | Open-source Kubernetes-native model serving platform. |
| [MCP Gateway](https://github.com/microsoft/mcp-gateway) | Reverse proxy and management layer for MCP servers. |
| [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) | Framework for training very large models across many GPUs. |
| [MLflow](https://github.com/mlflow/mlflow) | Open-source platform for ML experiment tracking and model registry. |
| [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) | Framework for training agents with reinforcement learning at scale. |
| [SPACE](https://github.com/perplexityai/SPACE) | Sandbox platform for running code from agents and users. |
| [Thinking Machines Tinker](https://thinkingmachines.ai/tinker/) | API for fine-tuning open-weight models. |
| [Transformers](https://github.com/huggingface/transformers) | Model library for text, vision, audio, and multimodal models. |
| [TRL](https://github.com/huggingface/trl) | Library for training language models with reinforcement learning. |
| [AWS Bedrock](https://aws.amazon.com/bedrock/) | Cloud foundation model hosting, agent, and RAG service. |
| [Databricks Mosaic AI](https://www.databricks.com/product/machine-learning) | Enterprise data platform for model training, serving, and governance. |
| [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry) | Unified cloud platform for building, evaluating, and deploying AI models. |
| [Modal](https://modal.com/) | Serverless Python infrastructure for running GPU/CPU jobs. |
| [Replicate](https://replicate.com/) | Cloud API platform for running open-source models on demand. |
| [RunPod](https://www.runpod.io/) | On-demand cloud GPU instances and serverless inference. |
| [Vertex AI](https://cloud.google.com/vertex-ai) | Google Cloud enterprise platform for Gemini model tuning, serving, and MLOps. |
| [Weights & Biases](https://wandb.ai/) | Platform for tracking experiments, dataset versioning, and evaluation. |

## Benchmarks and Leaderboards

| Resource | Notes |
| --- | --- |
| [AgentBench](https://github.com/THUDM/AgentBench) | Open benchmark for evaluating LLMs as multi-environment agents. |
| [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) | Open-source model tracking and evaluation benchmark by Hugging Face. |
| [SWE-bench](https://github.com/swe-bench/SWE-bench) | Benchmark dataset evaluating agents on real GitHub issues. |
| [WebArena](https://github.com/web-arena-x/webarena) | End-to-end web environment benchmark for web-based agents. |
| [AI Coding Daily](https://aicodingdaily.com/leaderboard) | Compares coding scores and average cost per prompt for model and harness combinations. |
| [Artificial Analysis](https://artificialanalysis.ai/) | Independent benchmark comparing model speed, latency, quality, and cost. |
| [LiveBench](https://livebench.ai/) | Uncontaminated continuously-updated benchmark suite for LLMs. |
| [LLM Stats](https://llm-stats.com/) | Aggregated stats for context length, pricing, and benchmark scores. |
| [Arena](https://arena.ai/) | Crowdsourced blind ranking of models, formerly LMArena. |
| [OpenRouter Rankings](https://openrouter.ai/rankings) | Real-world usage and token volume rankings across model providers. |
| [Terminal-Bench](https://www.tbench.ai) | Benchmark of agent work in a terminal. |
