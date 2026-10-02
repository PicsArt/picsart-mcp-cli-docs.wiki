# Integrations

Once you have validated a prompt or workflow in the [AI Playground](https://picsart.com/ai-playground/), you can bring Picsart into the AI agent or coding assistant you already work in. Generate images, animate a video, remove a background, or synthesize audio without switching windows.

These guides cover the exact setup for each agent.

## Supported agents

| Agent | Guide | Notes |
|---|---|---|
| Claude Code | [Claude Code](Integration-Claude-Code) | |
| Cursor | [Cursor](Integration-Cursor) | |
| Windsurf | [Windsurf](Integration-Windsurf) | Now called Devin Desktop |
| ChatGPT | [ChatGPT](Integration-ChatGPT) | Needs developer mode on a paid plan |
| Codex (OpenAI) | [Codex](Integration-Codex) | |
| VS Code Copilot | [VS Code](Integration-VS-Code) | VS Code 1.101 or later |
| Gemini CLI | [Gemini CLI](Integration-Gemini-CLI) | |
| Goose | [Goose](Integration-Goose) | |
| Raycast | [Raycast](Integration-Raycast) | |
| LM Studio | [LM Studio](Integration-LM-Studio) | 0.4.10 or later (0.4.12 on Windows) |
| Open WebUI | [Open WebUI](Integration-Open-WebUI) | 0.6.31 or later |
| AnythingLLM | [AnythingLLM](Integration-AnythingLLM) | Desktop only, through the `mcp-remote` bridge |
| LobeHub | [LobeHub](Integration-LobeHub) | Needs a version with the OAuth auth type |
| LibreChat | [LibreChat](Integration-LibreChat) | |
| Hermes Agent | [Hermes Agent](Integration-Hermes-Agent) | |
| OpenClaw | [OpenClaw](Integration-OpenClaw) | |
| n8n | [n8n](Integration-n8n) | |
| Dify | [Dify](Integration-Dify) | 1.6.0 or later |
| Gumloop | [Gumloop](Integration-Gumloop) | |
| Copilot Studio | [Copilot Studio](Integration-Copilot-Studio) | |

## Not supported yet

These agents cannot connect to the Picsart MCP server today, because they cannot run the Picsart sign-in (OAuth) for a remote server. The Picsart MCP server does not accept API keys, so there is no header-based workaround.

| Agent | Why | Use instead |
|---|---|---|
| [NemoClaw](Integration-NemoClaw) | Accepts remote servers only with one static credential, and cannot run a local bridge | [OpenClaw](Integration-OpenClaw), which NemoClaw is built on |
| AnythingLLM (Docker) | No browser inside the container to complete sign-in | [AnythingLLM Desktop](Integration-AnythingLLM) with the bridge |

## Skills vs MCP: which to connect

Both connect Picsart to an agent, but they work differently.

**Skills** are pre-built instruction bundles. Install a skill and the agent already knows how to use Picsart — you just describe the task in plain English. Fastest to set up. Best when you want to generate from a conversation without managing tool schemas.

**MCP** exposes every catalog tool directly: `picsart_generate`, `picsart_preflight`, `picsart_remove_bg`, and more. Use MCP when you want the agent to inspect cost before generating, validate parameters, or chain multiple operations in one turn.

You can use both at the same time — they do not conflict.

| | Skills | MCP |
|---|---|---|
| Install | One command or ZIP, plus the gen-ai CLI | One config block, nothing to install |
| Agent knows Picsart | Yes, pre-built | Via tool schema only |
| Can quote cost before generating | No | Yes |
| Can chain tools | No | Yes |
| Best for | Conversational generation | Workflow automation inside the agent |

## Prerequisites

**For MCP** you need only a Picsart account. The server is hosted by Picsart at `https://api.picsart.com/gen-ai/mcp`, so there is nothing to install. Your agent opens a browser window the first time it connects, and you sign in to Picsart there. Your agent must support remote (HTTP) MCP servers with OAuth sign-in.

You do not need the gen-ai CLI, `gen-ai login`, or an API key for MCP.

**For Skills only:** Skills run the gen-ai CLI, so [install the CLI](Installation) and run `gen-ai login` once before adding a skill.

## Not using an agent?

- **Want to experiment first?** Use the [AI Playground](https://picsart.com/ai-playground/) — no install required.
- **Need scheduled or batch generation?** Use the [CLI](CLI-Quickstart).
- **Building a product?** Use the [SDK](SDK) or the [REST API](REST-API).
