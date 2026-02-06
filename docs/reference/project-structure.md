---
title: Project Structure
description: Complete map of the OpenClaw repository layout and runtime-generated files
---

# Project Structure

This document maps every key directory and file in the OpenClaw monorepo, plus the runtime file tree that gets created at `~/.openclaw/` when the application runs.

---

## Repository Layout

### Root Config & Build Files

| File | Description |
|---|---|
| `package.json` | Workspace root; defines scripts (`build`, `test`, `check`, `dev`), dependencies, and pnpm workspace config |
| `pnpm-lock.yaml` | Lockfile for reproducible installs |
| `pnpm-workspace.yaml` | Declares workspace packages (`extensions/*`, `packages/*`, `skills/*`, `ui`) |
| `tsconfig.json` | Root TypeScript compiler options (ESM, strict) |
| `tsdown.config.ts` | Bundler config for producing `dist/` output |
| `vitest.config.ts` | Main unit test config (Vitest + V8 coverage) |
| `vitest.e2e.config.ts` | End-to-end test config |
| `vitest.unit.config.ts` | Unit-only test config |
| `vitest.live.config.ts` | Live test config (requires real API keys) |
| `vitest.gateway.config.ts` | Gateway integration test config |
| `vitest.extensions.config.ts` | Extension test config |
| `.oxlintrc.json` | Oxlint rules |
| `.oxfmtrc.jsonc` | Oxfmt formatting rules |
| `.pre-commit-config.yaml` | Pre-commit hooks (detect-secrets, shellcheck) |
| `.detect-secrets.cfg` | Secret detection config |
| `.secrets.baseline` | Known secret detection baseline (false positives) |
| `.env.example` | Example environment variables |
| `.npmrc` | npm/pnpm registry config |
| `.gitignore` | Git ignore rules |
| `.gitattributes` | Git attributes (line endings, binary handling) |
| `.shellcheckrc` | ShellCheck linter config |
| `.swiftformat` | Swift formatting rules (for native apps) |
| `.swiftlint.yml` | Swift lint rules (for native apps) |
| `Dockerfile` | Main Docker image for gateway/server |
| `Dockerfile.sandbox` | Sandbox Docker image |
| `Dockerfile.sandbox-browser` | Browser sandbox Docker image |
| `docker-compose.yml` | Docker Compose config for local multi-container runs |
| `docker-setup.sh` | Docker environment setup script |
| `fly.toml` / `fly.private.toml` | Fly.io deployment configs |
| `render.yaml` | Render deployment config |
| `openclaw.mjs` | CLI entry point (ES module shim) |
| `AGENTS.md` | Agent/contributor guidelines (also aliased as `CLAUDE.md`) |
| `CLAUDE.md` | Symlink to `AGENTS.md`; loaded by AI coding assistants |
| `CHANGELOG.md` | Release changelog |
| `CONTRIBUTING.md` | Contribution guidelines |
| `SECURITY.md` | Security policy |
| `LICENSE` | Project license |
| `README.md` | Project README with badges, install instructions, contributor list |
| `README-header.png` | Header image used in README |
| `appcast.xml` | Sparkle appcast for macOS auto-updates |
| `zizmor.yml` | GitHub Actions security scanner config |
| `docs.acp.md` | Documentation ACP (Agent Communication Protocol) spec |

---

### `src/` - Core Source Code

The main TypeScript source. Each subdirectory is a module.

| Directory | Description |
|---|---|
| `src/cli/` | CLI wiring, argument parsing, progress display (`progress.ts`), and tool definitions |
| `src/commands/` | CLI command implementations (e.g., `send`, `config`, `gateway`, `login`, `doctor`) |
| `src/config/` | Config parsing/validation, path resolution (`paths.ts`), session paths, types |
| `src/agents/` | Agent runtime, auth profiles, session management, Pi embedding |
| `src/gateway/` | Gateway HTTP server, WebSocket connections, route handlers |
| `src/channels/` | Channel abstraction layer, message routing interfaces |
| `src/routing/` | Message routing logic between channels and agents |
| `src/providers/` | LLM provider integrations (OpenAI, Anthropic, Google, etc.) |
| `src/sessions/` | Session lifecycle management utilities |
| `src/pairing/` | Device pairing flows (QR code, link-based) |
| `src/plugins/` | Plugin loader and lifecycle management |
| `src/plugin-sdk/` | SDK exposed to extension authors (`openclaw/plugin-sdk`) |
| `src/hooks/` | Hook system (pre/post message, lifecycle events) |
| `src/security/` | Security utilities (rate limiting, input sanitization) |
| `src/infra/` | Infrastructure: logging, env loading, networking, TLS, update checks |
| `src/logging/` | Structured logging utilities |
| `src/process/` | Process management (spawn, lifecycle, signals) |
| `src/daemon/` | Background daemon/service management |
| `src/cron/` | Scheduled task/cron job support |
| **Channel Implementations** | |
| `src/discord/` | Discord bot integration |
| `src/slack/` | Slack bot integration |
| `src/telegram/` | Telegram bot integration |
| `src/signal/` | Signal messenger integration |
| `src/imessage/` | iMessage integration (macOS) |
| `src/whatsapp/` | WhatsApp Web integration |
| `src/web/` | Web provider (browser-based chat) |
| `src/line/` | LINE messenger integration |
| **Media & Understanding** | |
| `src/media/` | Media processing pipeline (images, audio, video) |
| `src/media-understanding/` | Media analysis and transcription |
| `src/link-understanding/` | URL/link content extraction and summarization |
| `src/tts/` | Text-to-speech engine integration |
| **UI & Terminal** | |
| `src/terminal/` | Terminal rendering: tables (`table.ts`), colors (`palette.ts`), ANSI utils |
| `src/tui/` | Terminal UI (interactive mode) |
| `src/wizard/` | Setup wizard / onboarding prompts |
| `src/canvas-host/` | Canvas (A2UI) host runtime |
| `src/browser/` | Browser automation and extension integration |
| **Platform** | |
| `src/macos/` | macOS-specific utilities (menubar app bridge, AppleScript) |
| `src/acp/` | Agent Communication Protocol implementation |
| `src/auto-reply/` | Auto-reply logic for unattended message handling |
| `src/memory/` | Memory/vector DB integration layer |
| `src/compat/` | Backward compatibility shims |
| `src/node-host/` | Node.js host runtime utilities |
| **Shared & Utilities** | |
| `src/shared/` | Shared types and helpers used across modules |
| `src/types/` | TypeScript type definitions |
| `src/utils/` | General-purpose utility functions |
| `src/markdown/` | Markdown parsing and rendering |
| `src/docs/` | Documentation generation helpers |
| `src/scripts/` | Internal script utilities |
| **Test Support** | |
| `src/test-helpers/` | Test helper functions |
| `src/test-utils/` | Test utility wrappers |

Key top-level source files:

| File | Description |
|---|---|
| `src/version.ts` | Version string export |
| `src/logger.ts` | Global logger instance |
| `src/logging.ts` | Logging configuration |
| `src/utils.ts` | Root utility re-exports |

---

### `extensions/` - Channel & Feature Plugins

Optional plugins that extend OpenClaw. Each is its own workspace package with a `package.json`.

| Extension | Description |
|---|---|
| `extensions/discord/` | Discord channel plugin |
| `extensions/slack/` | Slack channel plugin |
| `extensions/telegram/` | Telegram channel plugin |
| `extensions/signal/` | Signal channel plugin |
| `extensions/imessage/` | iMessage channel plugin |
| `extensions/whatsapp/` | WhatsApp channel plugin |
| `extensions/msteams/` | Microsoft Teams channel plugin |
| `extensions/matrix/` | Matrix protocol channel plugin |
| `extensions/zalo/` | Zalo channel plugin |
| `extensions/zalouser/` | Zalo user-mode channel plugin |
| `extensions/line/` | LINE channel plugin |
| `extensions/mattermost/` | Mattermost channel plugin |
| `extensions/nextcloud-talk/` | Nextcloud Talk channel plugin |
| `extensions/googlechat/` | Google Chat channel plugin |
| `extensions/feishu/` | Feishu/Lark channel plugin |
| `extensions/nostr/` | Nostr protocol channel plugin |
| `extensions/twitch/` | Twitch chat channel plugin |
| `extensions/tlon/` | Tlon (Urbit) channel plugin |
| `extensions/bluebubbles/` | BlueBubbles (iMessage bridge) channel plugin |
| `extensions/voice-call/` | Voice call channel plugin |
| **Non-channel extensions** | |
| `extensions/llm-task/` | LLM task execution extension |
| `extensions/lobster/` | Lobster LLM integration |
| `extensions/memory-core/` | Core memory/vector DB extension |
| `extensions/memory-lancedb/` | LanceDB-backed memory extension |
| `extensions/open-prose/` | Open Prose writing extension |
| `extensions/diagnostics-otel/` | OpenTelemetry diagnostics extension |
| `extensions/copilot-proxy/` | Copilot proxy extension |
| `extensions/google-antigravity-auth/` | Google Antigravity auth provider |
| `extensions/google-gemini-cli-auth/` | Google Gemini CLI auth provider |
| `extensions/minimax-portal-auth/` | MiniMax portal auth provider |
| `extensions/qwen-portal-auth/` | Qwen portal auth provider |

---

### `skills/` - Built-in Tools

Self-contained tool implementations that agents can invoke. Each has its own directory with a `package.json`.

| Skill | Description |
|---|---|
| `skills/spotify-player/` | Spotify playback control |
| `skills/apple-notes/` | Apple Notes read/write |
| `skills/apple-reminders/` | Apple Reminders integration |
| `skills/bear-notes/` | Bear Notes integration |
| `skills/github/` | GitHub API interactions |
| `skills/imsg/` | iMessage sending tool |
| `skills/bluebubbles/` | BlueBubbles messaging tool |
| `skills/discord/` | Discord messaging tool |
| `skills/slack/` | Slack messaging tool |
| `skills/gemini/` | Google Gemini tool |
| `skills/oracle/` | Oracle query tool |
| `skills/food-order/` | Food ordering tool |
| `skills/gog/` | Google search tool |
| `skills/healthcheck/` | Service health check tool |
| `skills/voice-call/` | Voice call tool |
| `skills/session-logs/` | Session log viewer |
| `skills/openhue/` | Philips Hue control |
| `skills/clawhub/` | ClawHub integration |
| `skills/canvas/` | Canvas rendering tool |
| `skills/weather/` | Weather information |
| `skills/notion/` | Notion integration |
| `skills/obsidian/` | Obsidian vault integration |
| `skills/things-mac/` | Things 3 (macOS) task manager |
| `skills/trello/` | Trello board integration |
| `skills/coding-agent/` | Code generation agent |
| `skills/summarize/` | Content summarization |
| `skills/openai-image-gen/` | OpenAI image generation |
| `skills/openai-whisper/` | OpenAI Whisper (local) transcription |
| `skills/openai-whisper-api/` | OpenAI Whisper API transcription |
| `skills/sherpa-onnx-tts/` | Sherpa-ONNX text-to-speech |
| `skills/peekaboo/` | Screen capture / OCR tool |
| `skills/camsnap/` | Camera snapshot tool |
| `skills/video-frames/` | Video frame extraction |
| `skills/nano-pdf/` | PDF reading tool |
| `skills/nano-banana-pro/` | Banana Pro device tool |
| `skills/himalaya/` | Email (himalaya) tool |
| `skills/tmux/` | Tmux session management |
| `skills/mcporter/` | MCP (Model Context Protocol) porter |
| `skills/skill-creator/` | Meta-tool for creating new skills |
| `skills/model-usage/` | Model usage/cost tracker |
| `skills/1password/` | 1Password CLI integration |
| `skills/bird/` | Twitter/X integration |
| `skills/blogwatcher/` | Blog/RSS monitoring |
| `skills/blucli/` | Bluetooth CLI tool |
| `skills/sonoscli/` | Sonos speaker control |
| `skills/songsee/` | Song identification |
| `skills/eightctl/` | 8x8 (communication) tool |
| `skills/gifgrep/` | GIF search tool |
| `skills/goplaces/` | Location/places search |
| `skills/local-places/` | Local places lookup |
| `skills/ordercli/` | Order CLI tool |
| `skills/sag/` | Search aggregator tool |
| `skills/sherpa-onnx-tts/` | Local TTS engine |
| `skills/wacli/` | WhatsApp CLI tool |

---

### `apps/` - Native Applications

| Directory | Description |
|---|---|
| `apps/macos/` | macOS menubar app (Swift/SwiftUI) - gateway launcher and system tray |
| `apps/ios/` | iOS app (Swift/SwiftUI) |
| `apps/android/` | Android app (Kotlin) |
| `apps/shared/` | Shared Swift code (`OpenClawKit`) used by iOS and macOS apps |

---

### `ui/` - Web UI

| Path | Description |
|---|---|
| `ui/src/` | React + TypeScript web UI components |
| `ui/styles/` | CSS stylesheets |
| `ui/vite.config.ts` | Vite build config |
| `ui/vitest.config.ts` | Web UI test config |
| `ui/package.json` | Web UI workspace package |

---

### `docs/` - Documentation (Mintlify)

Hosted at `docs.openclaw.ai`. Internal links use root-relative paths without `.md` extensions.

| Directory | Description |
|---|---|
| `docs/start/` | Getting started guides |
| `docs/install/` | Installation instructions |
| `docs/cli/` | CLI command reference |
| `docs/gateway/` | Gateway configuration and troubleshooting |
| `docs/channels/` | Channel setup guides (per messaging platform) |
| `docs/providers/` | LLM provider configuration docs |
| `docs/concepts/` | Conceptual docs (agents, sessions, routing) |
| `docs/hooks/` | Hook system documentation |
| `docs/tools/` | Tool/skill documentation |
| `docs/platforms/` | Platform-specific docs (macOS, iOS, Android, Docker) |
| `docs/reference/` | Reference material (releasing, config schema, this file) |
| `docs/help/` | Contributor guides (submitting PRs, issues) |
| `docs/zh-CN/` | Chinese (zh-CN) translation (auto-generated pipeline) |
| `docs/.i18n/` | Translation glossary, memory, and pipeline config |
| `docs/images/` | Documentation images |
| `docs/mint.json` | Mintlify site configuration |

---

### `scripts/` - Development & Build Scripts

| Script | Description |
|---|---|
| `scripts/committer` | Scoped commit helper (used instead of raw `git add/commit`) |
| `scripts/release-check.ts` | Pre-release validation |
| `scripts/package-mac-app.sh` | Build and package macOS app |
| `scripts/codesign-mac-app.sh` | Code-sign macOS app |
| `scripts/create-dmg.sh` | Create macOS DMG installer |
| `scripts/restart-mac.sh` | Restart macOS gateway app |
| `scripts/clawlog.sh` | Query macOS unified logs for OpenClaw subsystem |
| `scripts/build-docs-list.mjs` | Generate docs navigation list |
| `scripts/docs-i18n/` | Documentation translation pipeline |
| `scripts/update-clawtributors.ts` | Regenerate contributor avatars in README |
| `scripts/docker/` | Docker build and test scripts |
| `scripts/systemd/` | Systemd service files for Linux deployments |
| `scripts/pre-commit/` | Pre-commit hook scripts |

---

### Other Directories

| Directory | Description |
|---|---|
| `test/` | E2E and integration test infrastructure (`fixtures/`, `helpers/`, `mocks/`, `setup.ts`, `global-setup.ts`) |
| `packages/` | Internal workspace packages (`clawdbot/`, `moltbot/` - legacy name refs) |
| `vendor/` | Vendored third-party code (`a2ui/` - Canvas A2UI bundle) |
| `assets/` | Images, icons, and branding assets |
| `patches/` | pnpm dependency patches |
| `git-hooks/` | Custom git hooks |
| `Swabble/` | Swift package for iOS/macOS shared utilities |
| `.github/` | GitHub Actions workflows, issue templates, PR templates, `labeler.yml` |
| `.pi/` | Pi embedded assistant prompts and git data (`prompts/`, `git/`) |
| `.vscode/` | VS Code workspace settings |
| `.agent/` | CI agent config |
| `.agents/` | Agent skill repository (`.agents/skills/`) |
| `dist/` | Build output (generated by `pnpm build`, gitignored) |
| `node_modules/` | Installed dependencies (gitignored) |

---

## Runtime File Structure (`~/.openclaw/`)

When OpenClaw runs, it creates a state directory at `~/.openclaw/`. This is the user's persistent data store.

### State Directory Resolution

The state directory is resolved in this order:

1. `OPENCLAW_STATE_DIR` env var (if set)
2. `CLAWDBOT_STATE_DIR` env var (legacy fallback)
3. First existing directory: `~/.openclaw/` > `~/.clawdbot/` > `~/.moltbot/` > `~/.moldbot/`
4. Default: `~/.openclaw/` (created on first run)

When using `--profile <name>`, the state directory becomes `~/.openclaw-<name>/`.

### Full Runtime Tree

```
~/.openclaw/
│
├── openclaw.json                    # Main config file (JSON5 format)
│                                    #   gateway settings, channel configs,
│                                    #   provider keys, agent defaults
│                                    #   Legacy names: clawdbot.json, moltbot.json
│
├── .env                             # Optional global environment variables
│                                    #   loaded on startup (does not override process env)
│
├── credentials/                     # OAuth credential storage
│   └── oauth.json                   #   OAuth tokens for web login and providers
│                                    #   Env override: OPENCLAW_OAUTH_DIR
│
├── agents/                          # Per-agent data (multi-agent support)
│   │
│   ├── default/                     # Default agent (agent ID = "default")
│   │   ├── agent/                   # Agent-specific config and auth
│   │   │   ├── auth-profiles.json   #   Per-provider API keys and OAuth tokens
│   │   │   └── .env.local           #   Optional per-agent env overrides
│   │   └── sessions/                # Session data for this agent
│   │       ├── sessions.json        #   Session metadata index (list of all sessions)
│   │       ├── <session-id>.jsonl   #   Session transcript (newline-delimited JSON)
│   │       └── <session-id>-topic-<topicId>.jsonl
│   │                                #   Topic-scoped transcript within a session
│   │
│   ├── <agent-id>/                  # Additional named agents (same structure)
│   │   ├── agent/
│   │   │   └── auth-profiles.json
│   │   └── sessions/
│   │       ├── sessions.json
│   │       └── *.jsonl
│   │
│   └── logs/                        # Agent runtime logs
│       └── <agent-id>.log
│
├── memory/                          # Vector DB / memory storage (per agent)
│   ├── <agent-id>.sqlite            #   SQLite-backed memory (fallback backend)
│   └── <agent-id>/                  #   LanceDB directory (if configured)
│       └── *.lance                  #     Lance columnar data files
│
├── browser/                         # Browser integration assets
│   └── chrome-extension/            #   Installed Chrome extension files
│
├── canvas/                          # Canvas (A2UI) asset cache
│
├── completions/                     # Shell completion scripts
│   ├── bash.sh                      #   Bash completions
│   ├── zsh.sh                       #   Zsh completions
│   └── fish.sh                      #   Fish completions
│
└── restart-sentinel.json            # Gateway restart marker (ephemeral)
```

### Key Environment Variable Overrides

| Variable | Purpose | Default |
|---|---|---|
| `OPENCLAW_STATE_DIR` | Root state directory | `~/.openclaw/` |
| `OPENCLAW_CONFIG_PATH` | Config file path | `<state_dir>/openclaw.json` |
| `OPENCLAW_OAUTH_DIR` | OAuth credentials directory | `<state_dir>/credentials/` |
| `OPENCLAW_AGENT_DIR` | Agent data directory override | `<state_dir>/agents/<id>/agent/` |
| `OPENCLAW_GATEWAY_PORT` | Gateway listen port | `18789` |
| `OPENCLAW_NIX_MODE` | Nix-managed mode (disables auto-install) | unset |
| `CLAWDBOT_STATE_DIR` | Legacy state directory override | (fallback for `OPENCLAW_STATE_DIR`) |

### Ephemeral / Temp Files

| Path | Description |
|---|---|
| `$TMPDIR/openclaw-<uid>/` | Gateway lock files (prevents duplicate instances) |
| `/tmp/openclaw-gateway.log` | Gateway stdout/stderr when launched via `nohup` |

### Config File (`openclaw.json`) Structure

The config file uses JSON5 format. Key sections:

```jsonc
{
  // Gateway settings
  "gateway": {
    "port": 18789,
    "mode": "local"       // "local" or "remote"
  },

  // Channel configurations
  "telegram": { "token": "..." },
  "discord": { "token": "..." },
  "slack": { "token": "...", "appToken": "..." },
  "signal": { /* ... */ },

  // LLM provider settings
  "providers": {
    "openai": { "apiKey": "..." },
    "anthropic": { "apiKey": "..." }
  },

  // Agent defaults
  "agents": {
    "default": {
      "provider": "openai",
      "model": "gpt-4o"
    }
  }
}
```

---

## Source Code Path Constants

These are defined in `src/config/paths.ts` and referenced throughout the codebase:

| Constant/Function | Resolves To |
|---|---|
| `resolveStateDir()` | `~/.openclaw/` (or env override) |
| `resolveConfigPath()` | `<state_dir>/openclaw.json` |
| `resolveOAuthDir()` | `<state_dir>/credentials/` |
| `resolveOAuthPath()` | `<state_dir>/credentials/oauth.json` |
| `resolveGatewayLockDir()` | `$TMPDIR/openclaw-<uid>/` |
| `resolveGatewayPort()` | `18789` (config/env override) |
| `DEFAULT_GATEWAY_PORT` | `18789` |
| `STATE_DIR` | Pre-resolved state directory |
| `CONFIG_PATH` | Pre-resolved config file path |
