# Hermes Chat App - Knowledge Catalog

Welcome to the central knowledge repository for the **Hermes Chat App**, organized under Google's Open Knowledge Format (OKF).

This knowledge graph is maintained continuously by human contributors and AI agents to serve as the single source of truth for architectural concepts, technical specifications, and development governance.

---

## 1. Project Governance & Standards

- **[Project Guidelines (AGENTS.md)](https://github.com/cfassoni/hermes-chat-app/blob/main/AGENTS.md)**: Core Karpathy principles, American English mandate, Git standards, and Spec-Driven rules.
- **[Product Backlog & Engineering Roadmap](backlog)**: Centralized deliverable tracking, phase statuses, and persona assignments.
- **[AI Dev Team Personas (.agents/personas/README.md)](https://github.com/cfassoni/hermes-chat-app/blob/main/.agents/personas/README.md)**: Specifications for specialized subagents (Architect, Coder, QA, Security, Reviewer).
- **[Audit & Change Log](log)**: Chronological history of knowledge base modifications.

---

## 2. Technical Specifications & RFCs (`specs/`)

| Specification ID | Title | Status | Concept Document |
| :--- | :--- | :--- | :--- |
| `spec-001-hermes-chat-core` | Master Specification & Architectural RFC | `active` | [SPEC-001](spec-001-hermes-chat-core) |
| `spec-sse-streaming-protocol` | Hermes SSE Streaming Protocol & Event Parser | `active` | [SSE Streaming Protocol](sse-streaming-protocol) |
| `spec-hitl-tool-execution` | Split-Runtime Human-In-The-Loop Tool Execution | `active` | [HITL Tool Execution](hitl-tool-execution) |
| `spec-multimodal-audio-pipeline` | Multimodal Ingestion & Bidirectional Audio | `active` | [Multimodal & Audio Pipeline](multimodal-audio-pipeline) |
| `spec-responsive-layout` | Responsive Layout Matrix & Design System | `active` | [Responsive Layout Matrix](responsive-layout) |
| `spec-notification-engine` | Cross-Platform Native Notification Engine | `active` | [Notification Engine](notification-engine) |
| `spec-windows-desktop-environment` | Windows Desktop Environment & Runtime Integration | `active` | [Windows Desktop Environment](windows-desktop-environment) |

---

## 3. Architecture & Domain Concepts (`architecture/`)

| Concept ID | Domain Area | Status | Document |
| :--- | :--- | :--- | :--- |
| `arch-system-topology` | System Topology & Multiplatform Architecture | `active` | [System Topology](system-topology) |
| `arch-data-model` | SQLite Database Schema & Persistence Model | `active` | [Data Model](data-model) |
| `arch-multi-agent-personas` | Multi-Agent Personas & Collaboration Topology | `active` | [Multi-Agent Personas](multi-agent-personas) |

---

## 4. Quality & Testing Strategy (`testing/`)

| Strategy ID | Scope | Status | Document |
| :--- | :--- | :--- | :--- |
| `test-quality-strategy` | Quality Assurance & Testing Strategy | `active` | [Quality & Testing Strategy](quality-and-testing-strategy) |

---

## 5. Design Assets & UI Concepts (`assets/mockups/`)

- **[Desktop UI Concept Mockup](https://github.com/cfassoni/hermes-chat-app/blob/main/documentation/assets/mockups/hermes-chat-desktop-mockup.jpg)**: Visual reference for Windows desktop & wide web viewport.
- **[Mobile UI Concept Mockup](https://github.com/cfassoni/hermes-chat-app/blob/main/documentation/assets/mockups/hermes-chat-mobile-mockup.jpg)**: Visual reference for Android mobile screen viewport.

---

## 6. Project Walkthroughs (`walkthroughs/`)

- **[Initial Architecture & Specifications Walkthrough](initial-architecture-and-specs)**: End-to-end summary of the initial architectural decisions, functional requirements, and OKF knowledge graph.
- **[Multi-Agent Personas Architecture Walkthrough](multi-agent-personas-walkthrough)**: Design, formalization, and operational mapping of the AI Dev Team personas across Antigravity, Claude Code, and OpenCode.
- **[Phase 1 Scaffolding & Multiplatform Baseline Walkthrough](phase-1-scaffolding-walkthrough)**: Multiplatform baseline setup with Tauri v2, React 19, TypeScript, Tailwind CSS, Vitest, and Cargo test runners.
- **[Phase 2.1 SQLite Persistence & Storage Layer Walkthrough](phase-2-sqlite-persistence-walkthrough)**: Local SQLite storage layer via bundled rusqlite in Tauri v2, DDL migrations, IPC commands, and polymorphic WebStorageAdapter.
- **[GitHub Wiki Documentation Sync Pipeline Walkthrough](wiki-sync-pipeline-walkthrough)**: Automated publication and continuous delivery pipeline syncing OKF documentation to GitHub Wiki upon PR merges.


