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
- [LLM APIs and Model Gateways](#llm-apis-and-model-gateways)
- [Open Models and Reasoning Models](#open-models-and-reasoning-models)
- [Local and Self-Hosted AI](#local-and-self-hosted-ai)
- [AI Chatbots and Multi-Model Interfaces](#ai-chatbots-and-multi-model-interfaces)
- [AI Coding and Developer Tools](#ai-coding-and-developer-tools)
  - [IDE and Editor Assistants](#ide-and-editor-assistants)
  - [Terminal and Autonomous Coding Agents](#terminal-and-autonomous-coding-agents)
  - [Coding Agent Managers](#coding-agent-managers)
- [Agent Frameworks and Orchestration](#agent-frameworks-and-orchestration)
- [Personal and Always-On Agents](#personal-and-always-on-agents)
- [Shared Workspaces for People and Agents](#shared-workspaces-for-people-and-agents)
- [Agent Skills and Plugins](#agent-skills-and-plugins)
- [LLM Applications, Workflow Nodes, and Templates](#llm-applications-workflow-nodes-and-templates)
- [Browser, Desktop, and Workflow Agents](#browser-desktop-and-workflow-agents)
  - [Browser and Computer Use](#browser-and-computer-use)
  - [Workflow Automation](#workflow-automation)
- [Image Generation and Visual Design](#image-generation-and-visual-design)
- [Video Generation and Visual Media](#video-generation-and-visual-media)
- [Audio and Music Generation](#audio-and-music-generation)
- [Voice and Speech AI](#voice-and-speech-ai)
- [3D Asset Generation](#3d-asset-generation)
- [RAG, Search, and Context Infrastructure](#rag-search-and-context-infrastructure)
  - [Web Search and External Retrieval](#web-search-and-external-retrieval)
  - [Vector Databases](#vector-databases)
  - [Graph RAG and Knowledge Graph Retrieval](#graph-rag-and-knowledge-graph-retrieval)
  - [Agent Memory Systems](#agent-memory-systems)
  - [Document Ingestion and RAG Processing](#document-ingestion-and-rag-processing)
  - [Full-Stack RAG Engines and Systems](#full-stack-rag-engines-and-systems)
- [Evaluation and Observability](#evaluation-and-observability)
- [Infrastructure, Deployment, and MLOps](#infrastructure-deployment-and-mlops)
- [Benchmarks and Leaderboards](#benchmarks-and-leaderboards)

## Major AI Ecosystems and Multi-Product Providers

### Western AI Ecosystems

| Provider | Product | Description |
| --- | --- | --- |
| **Anthropic** | [Claude](https://claude.ai/) | Flagship long-context web assistant for writing, coding, document analysis, and artifacts. |
| | [Claude API](https://www.anthropic.com/api) | Developer API for Claude models supporting vision, tool use, and computer use. |
| | [Claude Code](https://www.anthropic.com/claude-code) | Terminal-first autonomous coding agent for direct project edits. |
| **Google** | [Gemini](https://gemini.google.com/) | Flagship Google AI platform, assistant, Workspace integration, and multimodal ecosystem (includes Veo and NotebookLM integrations). |
| | [Antigravity](https://antigravity.google/) | Agentic AI coding platform and ecosystem available across CLI, Desktop, IDE extension, and SDK. |
| | [Gemini CLI](https://github.com/google-gemini/gemini-cli) | Open-source terminal agent powered by Gemini for local developer workflows. |
| | [Gemma Models](https://github.com/google-deepmind/gemma) | Lightweight open-weight model family designed for local device execution. |
| | [Google AI Studio](https://aistudio.google.com/) | Web prototyping environment for prompt engineering, Gemini API key management, developer API access, and Veo video generation. |
| | [Google Flow](https://flow.google/) | Google's generative creative and media platform incorporating Veo video generation models. |
| | [NotebookLM](https://notebooklm.google/) | Research assistant transforming uploaded documents into grounded notes and Audio Overviews (also accessible directly through Gemini). |
| | [Vertex AI](https://cloud.google.com/vertex-ai) | Google Cloud enterprise platform for Gemini model tuning, serving, and MLOps. |
| **Meta** | [AudioCraft](https://github.com/facebookresearch/audiocraft) | Open-source deep learning framework for audio and music generation. |
| | [Llama Open Models](https://github.com/meta-llama/llama-models) | Premier open-weight model family for local runtime, fine-tuning, and cloud deployment. |
| **Microsoft** | [Azure AI Foundry](https://azure.microsoft.com/en-us/products/ai-foundry) | Unified cloud platform for building, evaluating, and deploying AI models. |
| | [Phi Models](https://github.com/microsoft/Phi-3Cookbook) | Compact open model family optimized for local and edge execution. |
| | [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Open-source Model Context Protocol server for Playwright browser automation. |
| | [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | Enterprise agent SDK for C#, Python, and Java. |
| **Mistral AI** | [Mistral GitHub](https://github.com/mistralai) | Open-weight model repositories for dense and sparse mixture-of-experts models. |
| | [Mistral Platform](https://mistral.ai/) | Hosted API endpoints, Le Chat assistant, and commercial model platform. |
| **OpenAI** | [ChatGPT](https://chatgpt.com/) | Flagship AI assistant with web browsing, files, voice, image generation, and deep research. |
| | [Codex CLI](https://github.com/openai/codex) | Command-line developer agent for automated code generation and codebase editing. |
| | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Python agent framework with handoffs, guardrails, and tracing. |
| | [OpenAI Platform / API](https://platform.openai.com/) | Developer API access for text, reasoning (o1/o3), vision, realtime audio, and embeddings. |
| **Perplexity** | [Hydra](https://github.com/perplexityai/hydra) | Open-weight model for single-agent and multi-agent web research, linked here through its Rust harness, also named Hydra. |
| **xAI** | [Grok](https://x.ai/) | Realtime web-connected conversational model with vision and product features. |
| | [Grok Build](https://github.com/xai-org/grok-build) | Open-source CLI build and coding agent powered by Grok. |

### Eastern / Asian AI Ecosystems

| Provider | Product | Description |
| --- | --- | --- |
| **Alibaba / Qwen** | [Qwen Chat](https://chat.qwen.ai/) | Flagship web chat platform, multimodal assistant, and agent ecosystem. |
| | [Qwen Code](https://github.com/QwenLM/qwen-code) | Open-source Qwen-powered terminal coding assistant. |
| | [Qwen Open Weights](https://huggingface.co/Qwen) | Official open-weight releases (Qwen 2.5, Qwen-Coder, QWR) on Hugging Face and GitHub. |
| **DeepSeek** | [DeepSeek GitHub](https://github.com/deepseek-ai) | Open-weight repositories for reasoning (R1) and coding (V3) models. |
| | [DeepSeek Platform](https://www.deepseek.com/) | Hosted web assistant and commercial API endpoint for cost-effective inference. |
| **Moonshot AI / Kimi** | [Kimi Chat](https://kimi.moonshot.cn/) | Flagship web and mobile conversational assistant platform. |
| | [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code) | Open-source terminal agent for coding tasks. |
| | [Moonshot Platform](https://platform.moonshot.cn/) | Developer API endpoint platform. |
| **Xiaomi / MiMo** | [MiMo Platform](https://mimo.xiaomi.com/) | Xiaomi AI platform and model ecosystem. |
| | [MiMo-Code](https://github.com/XiaomiMiMo/MiMo-Code) | Open-source developer CLI agent by Xiaomi. |
| **Zhipu AI / GLM** | [GLM GitHub](https://github.com/zai-org/GLM-4) | Open-weight model releases for reasoning and agentic tasks. |
| | [Zhipu Platform](https://open.bigmodel.cn/) | Flagship model platform and Zhipu Qingyan assistant. |

## LLM APIs and Model Gateways

| Resource | Notes |
| --- | --- |
| [Groq](https://groq.com/) | Ultra-fast inference engine for open-weight models. |
| [LiteLLM](https://github.com/BerriAI/litellm) | Open-source API proxy for routing 100+ LLMs with unified input/output schemas. |
| [OpenRouter](https://openrouter.ai/) | Unified API gateway accessing many models with routing, fallbacks, and price comparisons. |
| [Portkey](https://portkey.ai/) | AI gateway for routing, fallback strategy, and latency control, now sold as Prisma AIRS AI Gateway. |
| [Together AI](https://www.together.ai/) | Cloud platform for open model inference, fine-tuning, and serverless hosting. |

## Open Models and Reasoning Models

| Resource | Notes |
| --- | --- |
| [OLMo](https://github.com/allenai/OLMo-core) | Open model family with fully open training artifacts and code. |
| [Poolside](https://github.com/poolsideai) | Open model platform and developer ecosystem for Laguna coding models. |
| [StarCoder2](https://github.com/bigcode-project/starcoder2) | Open code-focused LLM family. |

## Local and Self-Hosted AI

| Resource | Notes |
| --- | --- |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Open-source desktop/server private AI app with RAG, agents, and multi-model support. |
| [Jan](https://github.com/janhq/jan) | Offline-first desktop AI assistant and local model manager. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Core C/C++ inference engine for CPU, GPU, and Apple Silicon. |
| [Llamafile](https://github.com/Mozilla-Ocho/llamafile) | Executable single-file LLM distribution format by Mozilla. |
| [LocalAI](https://github.com/mudler/LocalAI) | OpenAI-compatible local inference server for CPU/GPU hardware. |
| [Ollama](https://github.com/ollama/ollama) | Local model runner with a simple CLI, REST API, and model library. |
| [SGLang](https://www.sglang.io/) | Open-source serving framework for language and multimodal models. |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput LLM serving engine for production local/cloud inference. |
| [LM Studio](https://lmstudio.ai/) | Free desktop app for discovering, downloading, and running local LLMs. |

## AI Chatbots and Multi-Model Interfaces

| Resource | Notes |
| --- | --- |
| [Berd](https://github.com/block/berd) | Open-source desktop app by Block for working with AI agents, built on the Goose backend. |
| [LibreChat](https://github.com/danny-avila/LibreChat) | Open-source self-hosted multi-model chat interface with plugin support. |
| [Open WebUI](https://github.com/open-webui/open-webui) | Feature-rich self-hosted AI Web UI supporting local and remote models. |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Local-first open-source chat frontend for custom prompts, agents, and personas. |
| [Perplexity](https://www.perplexity.ai/) | AI search engine and research assistant with cited web sources. |
| [Poe](https://poe.com/) | Multi-bot interface for testing and interacting with diverse AI models. |
| [TypingMind](https://www.typingmind.com/) | BYOK web interface with prompt libraries, plugins, and custom model endpoints. |

| [Seb AI](https://sebaioffical.lovable.app) | Free AI chat with free models S1 Mini/S1/S1 Pro/S2/Coder/S3, premium S4/S4.1, API, tools and reasoning; trained by Seb AI Inc. Studio: https://sebaioffical.lovable.app/webstudio |

## AI Coding and Developer Tools

### IDE and Editor Assistants

| Resource | Notes |
| --- | --- |
| [Zed](https://github.com/zed-industries/zed) | Open-source high-performance code editor with native AI assistant and agent mode. |
| [Amazon Q Developer](https://aws.amazon.com/q/developer/) | IDE assistant for coding, cloud, and security workflows. |
| [Cursor](https://cursor.com/) | AI-native IDE built around codebase-aware chat and multi-file edits. |
| [GitHub Copilot](https://github.com/features/copilot) | IDE code completion, chat, agent mode, and pull request assistance. |
| [JetBrains AI](https://www.jetbrains.com/ai/) | Deep AI completion and chat integrated across JetBrains IDEs. |
| [Kiro](https://github.com/kirodotdev/Kiro) | Agentic IDE by Amazon that turns prompts into specs, with a companion CLI; the linked repository is its issue tracker. |
| [Windsurf](https://windsurf.com/) | Agentic IDE with Cascade-style codebase interaction. |

### Terminal and Autonomous Coding Agents

| Resource | Notes |
| --- | --- |
| [Aider](https://github.com/Aider-AI/aider) | Open-source Git-aware terminal pair programmer for multi-file code editing. |
| [Cline](https://github.com/cline/cline) | Open-source VS Code extension for file editing, terminal execution, and tool use. |
| [CodeBuff](https://github.com/CodebuffAI/codebuff) | Fast open-source agent for automated codebase editing. |
| [CommandCode](https://github.com/CommandCodeAI/command-code) | Open-source agent CLI for command execution and refactoring. |
| [Crush](https://github.com/charmbracelet/crush) | Terminal-native interactive AI coding agent built with Charm CLI tools. |
| [Factory](https://github.com/Factory-AI/factory) | Development platform built around the Droid coding agent, available in the terminal, editors, and chat tools. |
| [Freehand](https://github.com/microsoft/FreeHand) | Minimal open-source agent harness by Microsoft with one bash tool and model-managed context. |
| [GitHub Copilot CLI](https://github.com/cli/cli) | Official GitHub command-line assistant for Copilot workflows. |
| [Goose](https://github.com/aaif-goose/goose) | Open-source AI Alliance developer agent for codebase automation. |
| [KiloCode](https://github.com/Kilo-Org/kilocode) | Open-source CLI agent for code execution and task automation. |
| [Kon](https://github.com/0xku/kon) | Open-source Python CLI coding agent for terminal pair programming. |
| [Mini-SWE](https://github.com/SWE-agent/mini-swe-agent) | Minimalist open-source software engineering agent for issue resolution. |
| [Oh My Pi (Omp)](https://github.com/can1357/oh-my-pi) | Open-source feature-expanded terminal coding agent frontend. |
| [OpenCode](https://github.com/anomalyco/opencode) | Open-source CLI coding agent for codebase navigation and edits. |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Open-source autonomous software engineering platform and agent. |
| [OpenInterpreter](https://github.com/openinterpreter/openinterpreter) | Open-source code interpreter running code locally in terminal. |
| [OpenSquilla](https://github.com/opensquilla/opensquilla) | Open-source coding agent featuring multi-provider smart cost routing. |
| [Pi](https://github.com/earendil-works/pi) | Open-source terminal coding agent with skills, prompt templates, and a TypeScript SDK. |
| [PR-Agent](https://github.com/qodo-ai/pr-agent) | Open-source AI pull request reviewer, doc generator, and code improver. |
| [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) | Open-source coding and research agent by Prime Intellect. |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | Open-source agent system for resolving real GitHub software engineering issues. |
| [Tau](https://github.com/huggingface/tau) | Open-source Python-based coding agent reference implementation. |
| [TmuxAI](https://github.com/alvinunreal/tmuxai) | Open-source Tmux-integrated terminal AI pair assistant. |
| [Warp](https://github.com/warpdotdev/warp) | AI-integrated terminal built for developer productivity. |
| [Qodo](https://www.qodo.ai/) | Code quality, test generation, and review platform for AI workflows. |

### Coding Agent Managers

Apps that launch, control and review several separate coding agents, such as Claude Code and Codex, from one interface.
They drive other agents instead of being one.

| Resource | Notes |
| --- | --- |
| [Orca](https://github.com/stablyai/orca) | Open-source desktop and mobile app that runs several coding agents in parallel Git worktrees, locally or on remote machines. |
| [PandaCode](https://github.com/aicodeking/pandacode) | Source-available desktop workspace that runs installed coding CLIs side by side with Git, a terminal, and a browser. |
| [T3 Code](https://github.com/pingdotgg/t3code) | Open-source desktop, web, and phone interface for controlling the coding agents installed on your machine. |
| [Traycer](https://github.com/traycerai/traycer) | Open-source desktop app that runs existing coding agents in parallel and lets them message each other. |

## Agent Frameworks and Orchestration

| Resource | Notes |
| --- | --- |
| [CrewAI](https://github.com/crewaiinc/crewai) | Multi-agent role-playing orchestration framework. |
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
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) | Open-source multi-agent framework for automated task orchestration. |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | Type-safe Python agent framework built on Pydantic. |
| [Rasa](https://github.com/RasaHQ/rasa) | Open-source conversational assistant framework, now in maintenance mode. |
| [Smolagents](https://github.com/huggingface/smolagents) | Lightweight code-first Python agent library from Hugging Face. |
| [SmolSwarm](https://github.com/huggingface/smol-swarm) | Recipes by Hugging Face for training and evaluating multi-agent swarms with open models. |

## Personal and Always-On Agents

Assistants that belong to one person, remember context, and keep working in the background across that person's apps and devices.

| Resource | Notes |
| --- | --- |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Open-source personal agent by Nous Research that remembers preferences and turns finished tasks into reusable skills. |
| [Infinitary](https://github.com/infinitary-labs/infinitary-apps) | Open-source desktop app where one lead agent plans your work, hands tasks to other agents, and runs schedules. |
| [Nanobot](https://github.com/HKUDS/nanobot) | Lightweight open-source personal agent with memory, scheduled tasks, and chat app connections. |
| [OpenClaw](https://github.com/openclaw/openclaw) | Open-source personal assistant that runs on your own computer and answers in your existing chat apps. |
| [Claude Duet](https://claude.com/product/claude-duet) | Proactive agent by Anthropic that watches connected apps, sends briefs, and picks up tasks. |
| [Dots](https://chatgpt.com/dots/) | Personal agents by OpenAI inside ChatGPT, each with its own cloud computer and memory. |
| [Gemini Spark](https://gemini.google/overview/productivity/) | Background agent by Google for tasks across Workspace and connected apps, now called Tasks in Gemini. |
| [Grok Bot](https://x.ai/bot) | Always-on agents by xAI that work in your tools from their own cloud computer. |
| [Muse](https://ai.meta.com/muse/) | Personal agent by Meta for everyday tasks on desktop, mobile, and WhatsApp. |

## Shared Workspaces for People and Agents

Shared rooms, channels, task boards, or org charts where people and AI agents work together as teammates.

| Resource | Notes |
| --- | --- |
| [Buzz](https://github.com/block/buzz) | Open-source, self-hostable team workspace by Block where people and agents share the same rooms and event log. |
| [LobeHub](https://github.com/lobehub/lobehub) | Self-hostable agent platform, formerly LobeChat, that adds AI agents to a team's existing chat apps. |
| [Paperclip](https://github.com/paperclipai/paperclip) | Open-source server and dashboard for managing a team of AI agents through tasks, org charts, budgets, and approvals. |
| [Switch](https://github.com/sandbox-quantum/switch) | Open-source rooms for people and agents in Slack, Teams, Discord, Telegram, and Mattermost, self-hosted or in the cloud. |

## Agent Skills and Plugins

| Resource | Notes |
| --- | --- |
| [Abide](https://github.com/coldteadotai/abide) | Hooks that flag coding-agent edits against rules in `AGENTS.md` and `CLAUDE.md` using the hosted Jev model. |
| [Honey for Devs](https://github.com/Green-PT/honey-for-devs) | Token optimization and anti-verbosity skill designed to eliminate conversational filler and enforce compact execution. |
| [I Have ADHD](https://github.com/ayghri/i-have-adhd) | Cognitive load reduction skill structuring outputs into action-first numbered steps with time estimates. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Open-source agent skill collection for TDD, debugging, code review, and domain modeling. |
| [mcpc](https://github.com/apify/mcpc) | CLI client for inspecting MCP servers and calling their tools over stdio or HTTP. |
| [Peon Ping](https://www.peonping.com/) | Audio alerts when a coding agent finishes or requests approval. |
| [pi-pstack skills](https://github.com/kkgogogo17/pi-pstack/tree/main/skills) | Open-source skill pack for the Pi coding agent stack. |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | Deep-first workflow focusing on rigorous planning, verification maintenance, unslop code cleaning, and parallelized execution. |
| [RTK](https://www.rtk-ai.app/) | CLI that filters verbose command output before it reaches a coding agent's context. |

## LLM Applications, Workflow Nodes, and Templates

| Resource | Notes |
| --- | --- |
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Curated collection of open-source agent, RAG, and voice application templates. |
| [Dify](https://github.com/langgenius/dify) | Open-source application platform for orchestrating LLMs, agents, and RAG. |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Autonomous open-source agent for web research and synthesis. |
| [Langflow](https://github.com/langflow-ai/langflow) | Visual canvas framework for constructing LangChain/LangGraph flows. |
| [STORM](https://github.com/stanford-oval/storm) | Stanford research project for automated deep-dive report generation. |

## Browser, Desktop, and Workflow Agents

### Browser and Computer Use

| Resource | Notes |
| --- | --- |
| [Agent S](https://github.com/simular-ai/Agent-S) | Open-source desktop computer GUI interaction framework. |
| [Browser Use](https://github.com/browser-use/browser-use) | Open-source Web automation framework driven by LLMs. |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Open-source web crawler designed for LLM extraction pipelines. |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Open-source API turning web pages into clean LLM Markdown. |
| [Jina Reader](https://github.com/jina-ai/reader) | Open-source URL reader converting HTML to structured LLM context. |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | Open-source vision-driven browser automation agent. |
| [Stagehand](https://github.com/browserbase/stagehand) | Open-source Playwright-based browser agent framework. |
| [Browserbase](https://www.browserbase.com/) | Cloud browser environment for executing web agent operations. |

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
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Open-source node-based pipeline interface for diffusion models. |
| [FLUX](https://github.com/black-forest-labs/flux) | Open-weight and API image generation models by Black Forest Labs. |
| [Ideogram](https://ideogram.ai/) | Image generation tool specialized in typography and graphic text. |
| [Leonardo AI](https://leonardo.ai/) | Generative image suite for game design and visual art. |
| [Midjourney](https://www.midjourney.com/) | Commercial image generation model known for high aesthetic quality. |
| [PhotoRoom](https://www.photoroom.com/) | E-commerce photo background generation and editing. |
| [Recraft](https://www.recraft.ai/) | Design-focused vector, icon, and brand asset generation platform. |
| [Stable Diffusion](https://github.com/Stability-AI/generative-models) | Open-weight image generation model ecosystem and architecture. |

## Video Generation and Visual Media

| Resource | Notes |
| --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Video rendering engine for HTML compositions that agents can edit and render from code. |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Open-source high-resolution video generation model. |
| [Kling AI](https://kling.ai/) | Text and image-to-video generation tool. |
| [Luma Dream Machine](https://lumalabs.ai/dream-machine) | Generative video and 3D-adjacent visual generation engine. |
| [Pika](https://pika.art/) | Video creation and prompt animation platform. |
| [Runway](https://runwayml.com/) | Creative video synthesis and generative camera control platform. |

## Audio and Music Generation

| Resource | Notes |
| --- | --- |
| [Stable Audio](https://www.stableaudio.com/) | Music and sound effect generator by Stability AI. |
| [Suno](https://suno.com/) | AI music generator creating full songs with lyrics and vocals. |
| [Udio](https://www.udio.com/) | High-fidelity generative music studio. |

## Voice and Speech AI

| Resource | Notes |
| --- | --- |
| [AssemblyAI](https://www.assemblyai.com/) | Speech recognition API with transcript analysis and intelligence. |
| [Deepgram](https://deepgram.com/) | Realtime speech-to-text and text-to-speech API. |
| [ElevenLabs](https://elevenlabs.io/) | Synthetic voice generation, voice clone, and conversational agent API. |
| [LiveKit Agents](https://github.com/livekit/agents) | Open-source framework for building realtime voice and video AI agents. |
| [Murmur](https://github.com/letsgetrusty/Murmur) | On-device dictation, text cleanup, and read-aloud for Apple Silicon Macs. |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | Open-source framework for real-time multimodal and voice agents. |
| [Vapi](https://vapi.ai/) | Low-latency orchestration API for voice assistants. |

## 3D Asset Generation

| Resource | Notes |
| --- | --- |
| [Meshy](https://www.meshy.ai/) | Text/image to textured 3D asset generation tool. |
| [Tripo AI](https://www.tripo3d.ai/) | Fast 3D model draft generator from prompts or images. |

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
| [Milvus](https://github.com/milvus-io/milvus) | Open-source cloud-native vector database for massive scale. |
| [pgvector](https://github.com/pgvector/pgvector) | Open-source vector similarity search extension for PostgreSQL. |
| [Pinecone](https://www.pinecone.io/) | Managed cloud vector database for production RAG systems. |
| [Qdrant](https://github.com/qdrant/qdrant) | High-performance open-source vector search engine built in Rust. |
| [Qdrant Edge](https://qdrant.tech/documentation/edge/) | Embedded vector search that runs inside the application process without a database server. |
| [Weaviate](https://github.com/weaviate/weaviate) | Open-source vector database with hybrid keyword and vector search. |

### Graph RAG and Knowledge Graph Retrieval

| Resource | Notes |
| --- | --- |
| [ActiveGraph](https://github.com/yoheinakajima/activegraph) | Open-source dynamic graph runtime for agent knowledge stores. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Open-source GraphRAG engine specialized for codebase structural context. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Open-source GraphRAG knowledge graph construction framework. |
| [GraphRAG](https://github.com/microsoft/graphrag) | Open-source Graph-based RAG extraction and reasoning engine. |
| [LightRAG](https://github.com/HKUDS/LightRAG) | Open-source lightweight graph retrieval engine for low-cost GraphRAG. |
| [Potpie](https://github.com/potpie-ai/potpie) | Open-source CLI that builds a local context graph of a codebase for coding agents to query. |

### Agent Memory Systems

| Resource | Notes |
| --- | --- |
| [Cognee](https://github.com/topoteretes/cognee) | Open-source memory and graph pipeline for AI app context. |
| [Hindsight](https://github.com/vectorize-io/hindsight) | Agent memory service that retrieves past information and synthesizes answers across stored memories. |
| [Mem0](https://github.com/mem0ai/mem0) | Open-source personalized memory layer for AI agents. |
| [Zep](https://github.com/getzep/zep) | Open-source long-term memory engine and graph store for agents. |

### Document Ingestion and RAG Processing

| Resource | Notes |
| --- | --- |
| [Docling](https://github.com/docling-project/docling) | Open-source document processing tool for PDF, DOCX, and images. |
| [LightOnOCR-2-1B](https://huggingface.co/lightonai/LightOnOCR-2-1B) | 1B-parameter OCR model for extracting text in reading order from scans and document images. |
| [QMD](https://github.com/tobi/qmd) | Local Markdown index with keyword search, semantic retrieval, and reranking for notes and docs. |
| [Unstructured](https://github.com/Unstructured-IO/unstructured) | Open-source document parsing library for RAG data preparation. |

### Full-Stack RAG Engines and Systems

| Resource | Notes |
| --- | --- |
| [PrivateGPT](https://github.com/zylon-ai/private-gpt) | Local, privacy-first open-source document Q&A application. |
| [Quivr](https://github.com/QuivrHQ/quivr) | Open-source second-brain and knowledge base app powered by RAG. |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Deep document understanding RAG engine with workflow capabilities. |

## Evaluation and Observability

| Resource | Notes |
| --- | --- |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | Open-source AI tracing and evaluation platform. |
| [Langfuse](https://github.com/langfuse/langfuse) | Open-source LLM observability, prompt management, and evals. |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Open-source CLI for testing prompts, security evals, and red-teaming. |
| [Ragas](https://github.com/explodinggradients/ragas) | Open-source evaluation framework for RAG architecture pipelines. |
| [Braintrust](https://www.braintrust.dev/) | Enterprise-ready evaluation platform for prompt and app testing. |
| [Helicone](https://www.helicone.ai/) | LLM gateway for logging, caching, and cost monitoring. |
| [LangSmith](https://www.langchain.com/langsmith) | Managed platform for tracing, testing, and monitoring LLM apps. |

## Infrastructure, Deployment, and MLOps

| Resource | Notes |
| --- | --- |
| [BentoML](https://github.com/bentoml/BentoML) | Open-source framework for building and serving AI applications. |
| [KServe](https://github.com/kserve/kserve) | Open-source Kubernetes-native model serving platform. |
| [MLflow](https://github.com/mlflow/mlflow) | Open-source platform for ML experiment tracking and model registry. |
| [AWS Bedrock](https://aws.amazon.com/bedrock/) | Cloud foundation model hosting, agent, and RAG service. |
| [Databricks Mosaic AI](https://www.databricks.com/product/machine-learning) | Enterprise data platform for model training, serving, and governance. |
| [Modal](https://modal.com/) | Serverless Python infrastructure for running GPU/CPU jobs. |
| [Replicate](https://replicate.com/) | Cloud API platform for running open-source models on demand. |
| [RunPod](https://www.runpod.io/) | On-demand cloud GPU instances and serverless inference. |
| [Weights & Biases](https://wandb.ai/) | Platform for tracking experiments, dataset versioning, and evaluation. |

## Benchmarks and Leaderboards

| Resource | Notes |
| --- | --- |
| [AgentBench](https://github.com/THUDM/AgentBench) | Open benchmark for evaluating LLMs as multi-environment agents. |
| [AI Coding Daily](https://aicodingdaily.com/leaderboard) | Compares coding scores and average cost per prompt for model and harness combinations. |
| [Artificial Analysis](https://artificialanalysis.ai/) | Independent benchmark comparing model speed, latency, quality, and cost. |
| [LiveBench](https://livebench.ai/) | Uncontaminated continuously-updated benchmark suite for LLMs. |
| [LMArena](https://lmarena.ai/) | Crowdsourced blind Elo ranking arena for LLMs. |
| [LLM Stats](https://llm-stats.com/) | Aggregated stats for context length, pricing, and benchmark scores. |
| [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) | Open-source model tracking and evaluation benchmark by Hugging Face. |
| [OpenRouter Rankings](https://openrouter.ai/rankings) | Real-world usage and token volume rankings across model providers. |
| [SWE-bench](https://github.com/swe-bench/SWE-bench) | Benchmark dataset evaluating agents on real GitHub issues. |
| [WebArena](https://github.com/web-arena-x/webarena) | End-to-end web environment benchmark for web-based agents. |
