# Awesome Agent Harness

A curated list of skills, workflows, tools, and harnesses for coding agents. Check each project's setup and agent compatibility; model usage and external services may incur charges. Entries note required accounts, hosted dependencies, and notable license restrictions.

## Contents

- [Skills](#skills)
  - [Development Workflow](#development-workflow)
  - [Codebase Understanding](#codebase-understanding)
  - [Frontend & Design](#frontend--design)
  - [Presentations & Video](#presentations--video)
  - [Product & Marketing](#product--marketing)
  - [Research](#research)
  - [Security](#security)
  - [Official Platform Skills](#official-platform-skills)
- [Skill Collections](#skill-collections)
- [Agent Systems & Harnesses](#agent-systems--harnesses)
- [Standards & References](#standards--references)

## Skills

### Development Workflow

- [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills) - Engineering skills for specifications, planning, implementation, testing, code review, web performance, and release.
- [Agent Desktop](https://github.com/vercel-labs/agent-desktop) - CLI, MCP server, C library, and skills for native desktop automation on macOS, Windows, and Linux. Requires OS permissions.
- [caveman](https://github.com/JuliusBrussee/caveman) - Skill for concise replies and technical writing. The optional CLI has opt-out usage telemetry. Cloud routing requires sign-in and shares prompt context.
- [Context Mode](https://github.com/mksglu/context-mode) - Local plugin that indexes tool output in SQLite so coding agents can retrieve relevant excerpts. Requires Node.js 24.15+ and runs commands with the host user's permissions. The optional paid Gateway routes model requests through a hosted server. Elastic License 2.0 (source-available).
- [Humanizer](https://github.com/blader/humanizer) - Skill for rewriting AI-sounding English prose, with optional voice matching from a writing sample. Rewrites can add details missing from the draft, so check them before publishing.
- [Matt Pocock Skills](https://github.com/mattpocock/skills) - Engineering skills for requirements interviews (`grill-me`, `grill-with-docs`), TDD, debugging, architecture, planning, and handoffs.
- [OpenSpec](https://github.com/Fission-AI/OpenSpec) - CLI for proposing, planning, and archiving changes against project specifications. The npm package requires Node.js 22.20+. Anonymous usage statistics are on by default outside CI and can be disabled.
- [planning-with-files](https://github.com/OthmanAdi/planning-with-files) - Persistent file-based planning for long-running agent tasks, with plans, findings, and progress kept in the project.
- [ponytail](https://github.com/DietrichGebert/ponytail) - Coding guidelines focused on YAGNI, reuse, standard libraries, and simpler implementations.
- [Superpowers](https://github.com/obra/superpowers) - Skills for brainstorming, planning, TDD, code review, and verification. The optional visual companion sends the plugin version when loading its logo unless telemetry is disabled.
- [Waza](https://github.com/tw93/Waza) - Engineering playbooks for planning, UI work, debugging, review, writing, research, and agent setup audits.
- [Worktrunk](https://github.com/max-sixty/worktrunk) - Git worktree CLI and skills for parallel coding workflows, with lifecycle hooks and merge support. Optional commit generation uses a model.

### Codebase Understanding

- [Archify](https://github.com/tt-a1i/archify) - Skill and CLI for interactive HTML architecture diagrams, explainers, codebase diagnosis, PR walkthroughs, and story videos. Requires Node.js 18+; includes opt-out update checks.
- [Graphify](https://github.com/Graphify-Labs/graphify) - Skill and CLI for building searchable knowledge graphs with HTML and Obsidian views. Requires Python 3.11.5–3.14. Code indexing runs locally. Document analysis can use local models or automatically select a hosted provider.

### Frontend & Design

- [Diagram Design](https://github.com/cathrynlavery/diagram-design) - Technical diagrams as HTML/SVG, with visual templates, brand onboarding, and theme support. No build step.
- [Hallmark](https://github.com/Nutlope/hallmark) - Design skill with themes and lint checks for websites and landing pages. Requires Node.js 18+. Browser checks need Chrome and `puppeteer-core`. Optional image generation uses a Together AI API key.
- [Impeccable](https://github.com/pbakaus/impeccable) - Design skill and CLI for building, refining, and auditing interfaces with project-specific design rules. Supports offline use and asks before enabling catalog telemetry. Daily update checks are opt-out.
- [Jakub Krehel Skills](https://github.com/jakubkrehel/skills) - Interface skills for reviewing accessibility, layout, typography, color, UI polish, and product copy, plus component-state and design-to-code tools. Figma builds require a Figma MCP server.
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) - Frontend skill for company websites with layout, typography, imagery, and visual checks. Its scripts require Node.js 22+ and Chrome, Edge, or Chromium.
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - UI/UX design guidance for styles, color palettes, typography, layouts, accessibility, and implementation patterns. The search script requires Python 3.
- [Web Performance Optimization](https://github.com/leongaooo/web-performance-optimization-skill) - Skill that turns "the page is slow" into a measurable business usable moment, runs one falsifiable experiment, and re-measures under the same conditions; ships an offline HAR summarizer that never echoes URLs. Skill text is Chinese. The HAR tool needs Python 3.9+ and no network.

### Presentations & Video

- [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) - Local video editing and automated output verification for coding agents. Requires FFmpeg 6.1+. No API key required.
- [HyperFrames](https://github.com/heygen-com/hyperframes) - Skills and CLI for editing footage and rendering HTML, CSS, and JavaScript animations as video. Local rendering needs Node.js 22.19+ and FFmpeg. Web Studio requires a HeyGen account and uses credits. Usage telemetry is opt-out in most regions.
- [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) - Video production skills and tools for research, scripting, editing, and rendering. Requires Python 3.10+, FFmpeg, and Node.js. Optional generation services need separate credentials. AGPL-3.0.
- [open-slide](https://github.com/open-slide/open-slide) - React slide framework with agent skills, live editing, and HTML, PDF, and PPTX export. The optional agent panel uses an authenticated Claude Code or Codex CLI.

### Product & Marketing

- [Claude SEO](https://github.com/AgriciDaniel/claude-seo) - Claude Code plugin for SEO audits, AI search visibility, technical checks, schema, and content analysis. Requires Python 3.11–3.14 and Node.js. Optional integrations may require paid API access.
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - Marketing workflows for copywriting, SEO, analytics, advertising, lifecycle messaging, pricing, launches, and conversion optimization.
- [PM Skills](https://github.com/phuryn/pm-skills) - Product workflows for discovery, strategy, PRDs, prioritization, research, analytics, launches, and growth.

### Research

- [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) - Academic research, writing, peer review, and revision workflows for Claude Code, with a [Codex adapter](https://github.com/Imbad0202/academic-research-skills-codex). Requires a signed-in Claude Code setup. Word and PDF export and some checks need extra tools. CC BY-NC 4.0.
- [last30days](https://github.com/mvanhorn/last30days-skill) - Research on recent discussions across social platforms, GitHub, and the web. Requires Python 3.12+. Some sources charge for API access. With model credentials available, automatic reranking can send the topic and selected excerpts to a provider.

### Security

- [clawsec](https://github.com/prompt-security/clawsec) - Security workflows for OpenClaw, Hermes, NanoClaw, and PicoClaw, including drift checks, audits, and skill integrity verification. AGPL-3.0.
- [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) - Multi-phase codebase security audits, CI diff reviews, and threat modeling with independent verification and structured findings. Requires a coding agent with subagent support, Node.js 18+, and Git; optional dependency checks query OSV and package registries after approval.
- [Codex Security](https://github.com/openai/codex-security) - Official CLI and TypeScript SDK for finding, validating, and fixing code vulnerabilities. Requires Node.js and Python 3.10+. Scans need ChatGPT sign-in, an API key, or AWS credentials for Amazon Bedrock. Some requests and findings require Trusted Access for Cyber.
- [Reverse Engineer Anything (REA)](https://github.com/morluto/rea/tree/main/.agents/skills/reverse-engineer-anything) - Skill and local CLI/MCP for binary and JavaScript/Electron investigation with source-linked evidence. Requires Node.js; deep native analysis needs an engine such as Ghidra or IDA.
- [SkillSpector](https://github.com/NVIDIA/SkillSpector) - NVIDIA scanner for agent skills with static checks, model analysis, and SARIF output. Requires Python 3.12+. Default scans send eligible file contents to the configured model provider and package names and versions to OSV.dev. `--no-llm` leaves OSV lookups enabled.
- [Trail of Bits Skills](https://github.com/trailofbits/skills) - Security analysis, testing, and audit workflows for Claude Code and Codex. CC BY-SA 4.0.

### Official Platform Skills

- [Cursor Team Kit](https://github.com/cursor/plugins/tree/main/cursor-team-kit) - Official Cursor plugin for CI, code review, shipping, and test reliability, including strict maintainability checks.
- [Gemini API Skills](https://github.com/google-gemini/gemini-skills) - Skills for Gemini APIs, SDKs, Live API, and model integration.
- [Google Skills](https://github.com/google/skills) - Skills for Google products, including Google Cloud, Firebase, BigQuery, Cloud Run, and GKE.
- [Microsoft Skills](https://github.com/microsoft/skills) - Skills, MCP servers, and custom agents for Microsoft products, SDKs, and cloud services.
- [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) - Web platform skills and CLI stewarded by Chrome, Edge, Firefox, and MDN for modern browser APIs, layouts, performance, and legacy-pattern scans. Requires Node.js 22+; includes opt-out anonymous telemetry. Guide content is CC BY 4.0.
- [.NET Agent Skills](https://github.com/dotnet/skills) - Official .NET/C# skills and host-specific custom agents maintained by the .NET team.
- [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) - Skills for Obsidian Markdown, properties, Bases, Canvas, CLI workflows, and web-to-Markdown extraction.
- [Stitch Design Skills](https://github.com/google-labs-code/stitch-skills) - Google Stitch skills for turning web apps into editable designs and generating React or React Native components from those designs. Requires the hosted Stitch MCP server and a Stitch API key.
- [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) - React, Next.js, composition, performance, and web design guidance from Vercel.

## Skill Collections

- [Agency Agents](https://github.com/msitarzewski/agency-agents) - Cross-domain specialist role library with installation and conversion scripts for multiple coding agents.
- [Claude Code Skills & Plugins](https://github.com/alirezarezvani/claude-skills) - Cross-domain skills, plugins, and agent templates for engineering, operations, marketing, security, leadership, and research.
- [OpenAI Plugins](https://github.com/openai/plugins) - Official Codex plugins for app development, design, project planning, and deployment. Some integrations require third-party accounts.

## Agent Systems & Harnesses

- [ECC](https://github.com/affaan-m/ECC) - Integrated skills, agents, hooks, memory, and security checks for coding agents. The universal installer requires Node.js 18+.
- [gstack](https://github.com/garrytan/gstack) - Skills for planning, code review, and shipping in Claude Code and Codex. Setup uses Git and Bun. The default Claude Code setup registers user-level hooks. New installs include opt-out usage telemetry, with consent requested first in Europe.
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) - Agent runtime that turns past tasks into reusable skills, maintains persistent memory, and delegates work to parallel subagents. Requires a model provider. Terminal commands run on the host by default.
- [oh-my-pi](https://github.com/can1357/oh-my-pi) - Coding agent harness (Pi fork) with TUI, SDK, RPC, and ACP interfaces, LSP and DAP support, parallel subagents, and cross-tool repo config discovery. Requires a model provider. Tool calls auto-approve on the host without OS sandboxing, repo hooks and MCP config load by default, and update checks are opt-out.
- [OpenClaw](https://github.com/openclaw/openclaw) - Self-hosted assistant that connects messaging channels to coding agents, tools, and skills. Requires a model provider. Tool sandboxing is off by default, and update telemetry is opt-out.
- [OpenCode](https://github.com/anomalyco/opencode) - Open-source coding agent with terminal, desktop, and web interfaces, build/plan modes, skills, plugins, and MCP support. Requires a model provider. Agent execution is not sandboxed, and update checks are opt-out.
- [Orbi](https://github.com/orbi-build/orbi) - Self-hosted Pi workflow that turns labeled GitHub issues into reviewed and merged PRs. Requires Python 3.14+, GitHub CLI authentication, and a model provider. Agents have unrestricted shell access. AGPL-3.0 or Sustainable Use License.
- [Orca](https://github.com/stablyai/orca) - Desktop, mobile, and CLI workspace for orchestrating existing CLI coding agents across parallel Git worktrees, remote hosts, and Slack, Linear, or GitHub bots. Requires installed, authenticated agents; includes opt-out telemetry.
- [Pi](https://github.com/earendil-works/pi) - Minimal, extensible coding agent harness with TUI, SDK, and RPC interfaces, plus skills, extensions, and shareable packages. Requires Node.js 22.19+ and a model provider. Commands run with the user's permissions by default, and update checks are opt-out.
- [Sage](https://github.com/ZHangZHengEric/Sage) - Agent runtime with Desktop, Server, and Python hosts, MCP tools, skills, and task-feedback evaluation of candidate versions. Requires Python 3.12+ and a model provider; local execution is not container-isolated.
- [Sandcastle](https://github.com/mattpocock/sandcastle) - TypeScript SDK and CLI for orchestrating sandboxed coding agents across Git branches. Isolation depends on the configured backend.
- [T3 Code](https://github.com/pingdotgg/t3code) - Web, desktop, and mobile control surface for existing coding agents. Requires installed, authenticated agents; remote access exposes their file and command permissions.

## Standards & References

- [Agent Skills Specification](https://github.com/agentskills/agentskills) - Specification and documentation for portable Agent Skills.
- [Anthropic Skills Reference](https://github.com/anthropics/skills) - Anthropic's reference skills and implementation examples.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for scope, placement, and entry guidelines.

## License

[MIT](LICENSE)
