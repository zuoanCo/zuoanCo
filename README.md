<div align="center">
  <img src="./assets/zk-hero.svg" width="100%" alt="zk - AI application engineer, session console" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/open_to_collaboration-3BE38A?style=flat-square" alt="open to collaboration" />
  <img src="https://img.shields.io/badge/building_in_public-4CC2FF?style=flat-square" alt="building in public" />
  <img src="https://img.shields.io/badge/since_2018-FFC061?style=flat-square" alt="since 2018" />
</p>

## Hi, I'm zk

**AI application engineer · product-minded builder.**

I turn fuzzy requirements into software people can actually use every day — agent runtimes, RAG pipelines, long-term memory, and the product surfaces that wrap them. My favourite work sits in the seam between *what a model can do* and *what a team can ship*.

> 把模糊需求拆成可运行、可交付的产品：Agent 运行时、RAG 知识库、模型接入，以及围绕它们的真实产品界面。判断标准是它能否稳定进入日常工作流，而不是能否做出一场演示。

| **Build** | **Agents** | **Craft** | **Ship** |
| :---: | :---: | :---: | :---: |
| TypeScript · Vue 3 · React · Python · Rust | Agent runtimes · MCP · RAG · memory | Interaction design · 3D / WebGL · visual systems | Docker Compose · Nginx · CI · release automation |

## 01 / Now

- **OpenViking** — shipping studio and cache fixes upstream: add-resource dialog scrolling ([#9398](https://github.com/volcengine/OpenViking/pull/9398)), connected-version footer ([#7744](https://github.com/volcengine/OpenViking/pull/7744)) and bounded query-cache TTL on shared Redis ([#6905](https://github.com/volcengine/OpenViking/pull/6905)); deterministic time-range filters still in review ([#7324](https://github.com/volcengine/OpenViking/pull/7324)).
- **masq-rs** — a memory-safe, dnsmasq-compatible DNS daemon in Rust: DNS over UDP/TCP, local authority, TTL-aware cache, domain routing and a strict configuration checker.
- **A design workbench** — a Vue + Claude Chat module: SSE streaming, multi-model adapters, prompt validation and marketing copy workflows.
- **A 3D career-chat site** — React 19 + Three.js + an agent runtime, streaming answers on top of a public, low-sensitivity career corpus.

## 02 / Agent skill library

I maintain [`zk-skills`](https://github.com/zk-skills), a public GitHub Organization for reusable Agent Skills. Each skill has its own repository so it can be installed, versioned and maintained independently.

**[Explore the organization](https://github.com/zk-skills)** · [Browse all repositories](https://github.com/orgs/zk-skills/repositories)

| Skill repository | What it does |
| :--- | :--- |
| [premium-cover-design](https://github.com/zk-skills/premium-cover-design) | Publication cover design system with recipes, layouts, typography pairings, credit systems and quality gates. |
| [human-ui](https://github.com/zk-skills/human-ui) | Frontend design engine for distinctive, high-end interfaces without generic AI styling. |
| [image-gen](https://github.com/zk-skills/image-gen) | OpenAI / NewAPI-compatible image generation toolkit with sync, async and batch workflows. |
| [manga-studio](https://github.com/zk-skills/manga-studio) | Comic workflow from story, character and worldbuilding inputs to panels, layouts and final prompts. |
| [deck-image-prompting](https://github.com/zk-skills/deck-image-prompting) | Page-by-page image prompt system for visually consistent image-led presentations. |
| [marketing-deep-research](https://github.com/zk-skills/marketing-deep-research) | Evidence-constrained reconstruction of observable marketing Deep Research workflows. |
| [super-creazy-html-ppt-in-work](https://github.com/zk-skills/super-creazy-html-ppt-in-work) | High-end single-file HTML presentation generator with themes, layouts, SVG icons and animation. |
| [elegant-ancient-narrative-style](https://github.com/zk-skills/elegant-ancient-narrative-style) | Turns modern text into restrained, contemporary prose with an elegant classical narrative sensibility. |

## 03 / Selected work

### Local-first document editing — [`vue-onlyoffice-local`](https://github.com/zuoanCo/vue-onlyoffice-local) · [live demo](https://onlyoffice.zkhi.top)
DOCX / XLSX / PPTX open as Blob URLs and edited entirely in the browser: no uploads, no document server. One zero-dependency core plus adapters for Vue 2/3, React, Angular and vanilla JS. 9 stars

### masq-rs — [`masq-rs`](https://github.com/zuoanCo/masq-rs)
A memory-safe, dnsmasq-compatible DNS/DHCP daemon in Rust: DNS over UDP and TCP, longest-suffix local rules, TTL-aware positive and negative caching, domain-specific upstream routing and a strict dnsmasq-style configuration checker. Guarded by CI, CodeQL, cargo-audit and release automation.

### HalluciGuard — [`halluciguard`](https://github.com/zuoanCo/halluciguard) · [live demo](https://halluciguard.zkhi.top)
A reliability layer between the model and the user. Claim-level verification, grounding checks, consistency analysis and citation verification turn *"I think this answer is good"* into a score you can reason about. 1 star

### zodstructor — [`zodstructor`](https://github.com/zuoanCo/zodstructor) · [live demo](https://zodstructor.zkhi.top)
Structured output for TypeScript LLM apps: define the contract once with Zod, get provider-native structured output, tool calling, validation-repair retries, network retries and streaming. 1 star

### guard-arch — [`guard-arch`](https://github.com/zuoanCo/guard-arch)
A modular AI agent runtime that unifies Agent, Skill, Tool, Memory, Context, Permission, Sandbox and Model behind one abstraction — the infrastructure for agents that are extensible, controllable and sustainable. 1 star

### vue3-super-tree — [`vue3-super-tree`](https://github.com/zuoanCo/vue3-super-tree)
A tree component for Vue 3 that folds a wide range of everyday tree requirements into one package. 3 stars

### Seedance Story Director — [`Seedance-Story-Director-Plugin`](https://github.com/zuoanCo/Seedance-Story-Director-Plugin)
An enterprise-native OpenClaw plugin: a story text becomes an executable shot plan, Seedance 2.0 renders the clips, and the pieces are assembled locally into a deliverable short video. 2 stars

## 04 / Upstream contributions

| Project | What I worked on |
| :--- | :--- |
| [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Deterministic time-range filters for session/directory listing · bounded query-cache TTL on shared Redis · per-backend tool-result media support · self-space fallback when memory ranges resolve to no writable target |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | Silent cron replies · reasoning-prefixed `NO_REPLY` suppression · subagent session reactivation · browser SSRF policy in the sandbox · han normalization for lexical sub-queries |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Trim the glibc heap after document analysis to prevent OOM |
| [penpot/penpot](https://github.com/penpot/penpot) | Plugin API: context-menu contributions, non-modal panels/dialogs and anchor-based placement helpers |
| [vueuse/vueuse](https://github.com/vueuse/vueuse) · [shlinkio/shlink](https://github.com/shlinkio/shlink) · [Trae-AI/TRAE](https://github.com/Trae-AI/TRAE) | Issue reports and fixes around scrolling, access limits and model support |

## 05 / Stack

**Frontend** — TypeScript · JavaScript · Vue 3 · React 19 · Vite · Three.js · Tailwind
**AI & agents** — Agent runtimes · MCP · RAG · long-term memory · OpenAI-compatible Responses API · DeepSeek Harness (ACP)
**Backend & infra** — Python · FastAPI · Flask · Flutter · Docker Compose · Nginx · Linux · MySQL
**Tooling** — PowerShell · Rust · GitHub Actions · VS Code

## 06 / Telemetry

<div align="center">
  <img src="./assets/zk-telemetry.svg" width="100%" alt="zk - activity telemetry: commits, pull requests, repos and stars" />
</div>

---

<p align="center">
  <sub>Built by zk — design, engineering, automation. <a href="https://github.com/zuoanCo?tab=repositories">More repos →</a></sub>
</p>
