# Documentation Audit & Change Log

This file tracks all modifications, additions, and deprecations within the `documentation/` knowledge graph in compliance with Google's Open Knowledge Format (OKF) specification.

### [2026-09-06] - Enhancement: GitHub Wiki Flat Rendering, Frontmatter Stripping & Gollum Slugs
- **Action:** Upgraded `scripts/sync-wiki.mjs` to optimize GitHub Wiki rendering based on user feedback.
- **Artifacts:**
  - Updated [`scripts/sync-wiki.mjs`](https://github.com/cfassoni/hermes-chat-app/blob/main/scripts/sync-wiki.mjs): Added root flattening for all markdown documents, stripped YAML frontmatter, normalized internal links to Gollum slugs without `.md` or path prefixes, routed asset image links to raw GitHub URLs, and enabled empty directory pruning.
  - Updated [`src/tests/sync-wiki.test.ts`](https://github.com/cfassoni/hermes-chat-app/blob/main/src/tests/sync-wiki.test.ts): Extended Vitest test suite covering root flattening, frontmatter removal, Gollum slugs, and directory cleanup.
- **Context:** GitHub Wiki (Gollum engine) renders best when pages are flat at root without path prefixes, internal links use clean page slugs without `.md`, frontmatter is stripped to prevent raw YAML rendering, and asset images point to raw GitHub URLs.

### [2026-09-06] - Continuous Delivery: GitHub Wiki Automated Documentation Sync Pipeline
- **Action:** Implemented automated continuous delivery pipeline publishing OKF documentation to GitHub Wiki upon PR merges to `main` and on manual dispatch.
- **Artifacts:**
  - Added [`scripts/sync-wiki.mjs`](https://github.com/cfassoni/hermes-chat-app/blob/main/scripts/sync-wiki.mjs) (Node.js OKF to Wiki sync engine).
  - Added [`.github/workflows/publish-wiki.yml`](https://github.com/cfassoni/hermes-chat-app/blob/main/.github/workflows/publish-wiki.yml) (CI/CD publishing workflow).
  - Added [`src/tests/sync-wiki.test.ts`](https://github.com/cfassoni/hermes-chat-app/blob/main/src/tests/sync-wiki.test.ts) (Automated Vitest test suite).
  - Added [`documentation/walkthroughs/wiki-sync-pipeline-walkthrough.md`](wiki-sync-pipeline-walkthrough).
  - Updated [`documentation/index.md`](Home) (bumped to v0.7.0).
  - Updated [`documentation/backlog.md`](backlog) (registered `INFRA-001`).
- **Context:** Automated wiki synchronization to eliminate documentation drift, making all OKF architectural documents, specs, and walkthroughs available on the repository's native GitHub Wiki.

### [2026-09-06] - Formalization of Centralized Product Backlog & Roadmap
- **Action:** Created centralized, atomic OKF engineering backlog and roadmap with explicit phase statuses, DoD criteria, and multi-agent persona assignments.
- **Artifacts:**
  - Added [`documentation/backlog.md`](backlog).
  - Updated [`documentation/index.md`](Home).
- **Context:** Established explicit, transparent tracking for upcoming project deliveries to eliminate investigative overhead and provide direct visibility over multi-agent task execution.

### [2026-09-06] - Learning Capture: Windows Runtime, Loopback & DWM Z-Order Standards
- **Action:** Captured and formalized critical platform learnings regarding Windows 11 loopback DNS resolution, Microsoft Edge WebView2 lifecycle, and Windows DWM foreground elevation traps.
- **Artifacts:**
  - Added [`.agents/skills/tauri-windows-troubleshooting/SKILL.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/skills/tauri-windows-troubleshooting/SKILL.md).
  - Added [`documentation/specs/windows-desktop-environment.md`](windows-desktop-environment).
  - Updated [`documentation/index.md`](Home) (bumped to v0.6.0).
  - Cleaned and stabilized [`src-tauri/src/lib.rs`](https://github.com/cfassoni/hermes-chat-app/blob/main/src-tauri/src/lib.rs) and [`src-tauri/tauri.conf.json`](https://github.com/cfassoni/hermes-chat-app/blob/main/src-tauri/tauri.conf.json).
- **Context:** Resolved debug window startup behavior where `set_always_on_top` cycling caused immediate DWM window demotion to background, and IPv6 resolution caused loopback delays. Standardized IPv4 binding (`127.0.0.1:1420`) and non-invasive window presentation.

### [2026-09-06] - Phase 2.1 SQLite Persistence & Storage Layer
- **Action:** Implemented local-first SQLite persistence layer via bundled `rusqlite` in Tauri v2, automated DDL schema migrations, IPC commands, and polymorphic `StorageAdapter` pattern.
- **Artifacts:**
  - Added [`documentation/walkthroughs/phase-2-sqlite-persistence-walkthrough.md`](phase-2-sqlite-persistence-walkthrough).
  - Updated [`documentation/index.md`](Home) (bumped to v0.5.0).
  - Implemented native backend database module: `src-tauri/src/db/` (`mod.rs`, `models.rs`, `schema.rs`).
  - Implemented Tauri IPC commands: `src-tauri/src/commands/db.rs`.
  - Implemented frontend storage layer: `src/services/storage/` (`types.ts`, `TauriStorageAdapter.ts`, `WebStorageAdapter.ts`, `index.ts`).
  - Hydrated React 19 UI with storage adapter: `src/App.tsx`.
- **Context:** Approved implementation plan on branch `feat/sqlite-persistence`. All Vitest unit tests and Rust Cargo test suites passed with 100% green status.

### [2026-09-06] - Phase 1 Scaffolding & Multiplatform Baseline

- **Action:** Activated master specification SPEC-001 and delivered complete multiplatform scaffolding with Tauri v2 (Rust), React 19, TypeScript, Tailwind CSS, Vitest, and Cargo.
- **Artifacts:**
  - Updated [`documentation/specs/spec-001-hermes-chat-core.md`](spec-001-hermes-chat-core) (`status: active`, v1.0.0).
  - Added [`documentation/walkthroughs/phase-1-scaffolding-walkthrough.md`](phase-1-scaffolding-walkthrough).
  - Updated [`documentation/index.md`](Home) (bumped to v0.4.0).
  - Scaffolded native host and frontend baseline: `src-tauri/`, `src/`, `package.json`, `vite.config.ts`, `tsconfig.json`, `index.html`.
- **Context:** Approved implementation plan for Phase 1 baseline on isolated branch `feat/project-scaffolding`. All Vitest and Cargo test suites passed with 100% green status.

### [2026-09-06] - Multi-Agent Personas Architecture & Specifications
- **Action:** Established the AI Dev Team multi-agent personas framework with atomic specifications, architectural concept, and governance synchronization across Antigravity, Claude Code, and OpenCode.
- **Artifacts:**
  - Added [`.agents/personas/architect.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/architect.md).
  - Added [`.agents/personas/coder.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/coder.md).
  - Added [`.agents/personas/qa-engineer.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/qa-engineer.md).
  - Added [`.agents/personas/security-gatekeeper.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/security-gatekeeper.md).
  - Added [`.agents/personas/reviewer.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/reviewer.md).
  - Added [`.agents/personas/README.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/README.md).
  - Added [`documentation/architecture/multi-agent-personas.md`](multi-agent-personas).
  - Added [`documentation/walkthroughs/multi-agent-personas-walkthrough.md`](multi-agent-personas-walkthrough).
  - Updated [`documentation/index.md`](Home) (bumped to v0.3.0).
  - Updated [`AGENTS.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/AGENTS.md) (added Section 9).
  - Updated [`CLAUDE.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/CLAUDE.md) (added Section 9).
- **Context:** Approved implementation plan to provide vendor-neutral, interoperable developer personas operating on a Hub-and-Spoke model with state sharing through the Google OKF knowledge graph.

### [2026-09-06] - Governance Clarification: Project Language vs Chat Language
- **Action:** Refined the Core Rule for project language to distinguish written project artifacts from agent-user chat communication.
- **Artifacts:**
  - Updated [`AGENTS.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/AGENTS.md) (Core Rule).
  - Updated [`CLAUDE.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/CLAUDE.md) (Core Rule).
- **Context:** User instruction to clarify that while all written artifacts (code, specs, commits, tests) must remain in American English, the chat interaction between user and agent adheres to the language initiated in the chat session.

### [2026-09-06] - Milestone Walkthroughs Rule & Protocol Mandate
- **Action:** Formally encoded the proactive milestone walkthrough mandate in project rules and the `google-okf` specialized skill.
- **Artifacts:**
  - Updated [`AGENTS.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/AGENTS.md) and [`CLAUDE.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/CLAUDE.md) (Section 7).
  - Updated [`.agents/skills/google-okf/SKILL.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/skills/google-okf/SKILL.md) with Section 6.
- **Context:** Established autonomous, proactive authoring of milestone walkthrough documents under `documentation/walkthroughs/` across all development phases.

### [2026-09-06] - Initial Architecture & Specs Walkthrough Added
- **Action:** Created unified initial project walkthrough document and registered `walkthroughs/` directory in catalog.
- **Artifacts:**
  - Added [`documentation/walkthroughs/initial-architecture-and-specs.md`](initial-architecture-and-specs).
  - Updated [`documentation/index.md`](Home).
- **Context:** User instruction to preserve the complete architecture and specification walkthrough inside the Google OKF documentation tree.

### [2026-09-06] - Learned Rule Update & google-okf Skill Creation
- **Action:** Formalized the strict atomic concept mandate in project rules and created the dedicated `google-okf` specialized agent skill.
- **Artifacts:**
  - Added [`.agents/skills/google-okf/SKILL.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/skills/google-okf/SKILL.md).
  - Updated [`AGENTS.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/AGENTS.md) and [`CLAUDE.md`](https://github.com/cfassoni/hermes-chat-app/blob/main/CLAUDE.md) (Section 7).
- **Context:** User `/learn` approval to enforce the "LLM-Wiki" atomic concept architecture across all future agent interactions.

### [2026-09-06] - Google OKF Atomic Concepts Decomposition
- **Action:** Decomposed monolithic specification into discrete, concept-oriented atomic markdown documents adhering strictly to Google Open Knowledge Format (OKF).
- **Artifacts:**
  - Added [`documentation/architecture/system-topology.md`](system-topology).
  - Added [`documentation/architecture/data-model.md`](data-model).
  - Added [`documentation/specs/sse-streaming-protocol.md`](sse-streaming-protocol).
  - Added [`documentation/specs/hitl-tool-execution.md`](hitl-tool-execution).
  - Added [`documentation/specs/multimodal-audio-pipeline.md`](multimodal-audio-pipeline).
  - Added [`documentation/specs/responsive-layout.md`](responsive-layout).
  - Added [`documentation/specs/notification-engine.md`](notification-engine).
  - Added [`documentation/testing/quality-and-testing-strategy.md`](quality-and-testing-strategy).
  - Updated [`documentation/specs/spec-001-hermes-chat-core.md`](spec-001-hermes-chat-core) as Master RFC.
  - Updated [`documentation/index.md`](Home).
- **Context:** Enforced true OKF granularity ("LLM-wiki" pattern of atomic concepts) for optimal human readability and efficient, modular AI context ingestion.

### [2026-09-06] - SPEC-001 Architectural Refinement & Notification Engine
- **Action:** Refined functional requirements and added cross-platform notification engine to SPEC-001.
- **Artifacts:**
  - Updated [`documentation/specs/spec-001-hermes-chat-core.md`](spec-001-hermes-chat-core).
- **Context:** Incorporated decisions for internal media sandbox copying, per-project CWD scoping, exact-command HITL authorization, 30s timeouts, background multitasking streams, and native notification triggers (HITL alerts, completion, and Hermes Cron alarms).

### [2026-09-06] - UI Design Mockups & Responsive Matrix
- **Action:** Created and integrated high-fidelity Desktop and Mobile visual design concepts.
- **Artifacts:**
  - Added [`documentation/assets/mockups/hermes-chat-desktop-mockup.jpg`](https://github.com/cfassoni/hermes-chat-app/blob/main/documentation/assets/mockups/hermes-chat-desktop-mockup.jpg).
  - Added [`documentation/assets/mockups/hermes-chat-mobile-mockup.jpg`](https://github.com/cfassoni/hermes-chat-app/blob/main/documentation/assets/mockups/hermes-chat-mobile-mockup.jpg).
  - Updated [`documentation/specs/spec-001-hermes-chat-core.md`](spec-001-hermes-chat-core) with responsive design matrix (Section 4.7) and image embeds.
- **Context:** Visual alignment for multiplatform UX across Windows desktop and Android mobile viewports.

### [2026-09-06] - SPEC-001 Authored
- **Action:** Created initial technical and architectural specification for Hermes Chat App.
- **Artifacts:**
  - Added [`documentation/specs/spec-001-hermes-chat-core.md`](spec-001-hermes-chat-core).
  - Updated [`documentation/index.md`](Home).
- **Context:** Defined multiplatform architecture (Tauri v2 + Rust + React + TS), SSE protocol parsing, split-runtime HITL tool execution, and Definition of Done.

### [2026-09-06] - Knowledge Base Initialization
- **Action:** Created initial Google OKF knowledge bundle.
- **Artifacts:**
  - Added [`documentation/index.md`](Home) (Central Knowledge Catalog).
  - Added [`documentation/log.md`](log) (Audit & Change Log).
- **Context:** Initialized knowledge structure to govern Agile Spec-Driven Design for **hermes-chat-app**.
