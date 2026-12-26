# Academic Lab (`@tupynambalucas/academic-lab`)

A structured, automated monorepo dedicated to accumulating and organizing academic knowledge and AI-assisted research using Docusaurus v3 and the Diataxis framework.

---

## 1. Overview

This repository serves as a comprehensive learning and reference environment for academic studies. It combines AI agents, web extraction tools, and modular Docusaurus collections to build and maintain a high-fidelity technical knowledge hub.

---

## 2. Workspace Structure & Navigation

| Unit                 | Path                              | Documentation                                                     | Agent Context                                                     | Purpose                                                                                                   |
| :------------------- | :-------------------------------- | :---------------------------------------------------------------- | :---------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **Knowledge Base**   | `knowledge-base/`                 | [`knowledge-base/README.md`](./knowledge-base/README.md)          | [`knowledge-base/AGENTS.md`](./knowledge-base/AGENTS.md)          | Central Docusaurus hub coordinating collections, preset, theme, and portal app.                           |
| **Collections**      | `knowledge-base/collections/`     | [`collections/README.md`](./knowledge-base/collections/README.md) | [`collections/AGENTS.md`](./knowledge-base/collections/AGENTS.md) | Modular `pt-BR` MDX documentation and blog collections.                                                   |
| **Preset Package**   | `knowledge-base/packages/preset/` | [`preset/README.md`](./knowledge-base/packages/preset/README.md)  | [`preset/AGENTS.md`](./knowledge-base/packages/preset/AGENTS.md)  | Custom Docusaurus preset for dynamic collection resolution and remark plugins.                            |
| **Theme Package**    | `knowledge-base/packages/theme/`  | [`theme/README.md`](./knowledge-base/packages/theme/README.md)    | [`theme/AGENTS.md`](./knowledge-base/packages/theme/AGENTS.md)    | Custom Docusaurus theme plugin and Infima/Tailwind stylesheets.                                           |
| **Main Portal App**  | `knowledge-base/apps/main/`       | [`apps/main/README.md`](./knowledge-base/apps/main/README.md)     | [`apps/main/AGENTS.md`](./knowledge-base/apps/main/AGENTS.md)     | Primary Docusaurus portal application serving academic collections.                                       |
| **Configuration**    | `config/`                         | [`config/README.md`](./config/README.md)                          | [`config/AGENTS.md`](./config/AGENTS.md)                          | Centralized [`project.config.ts`](./config/src/project.config.ts), Prettier, and TypeScript base configs. |
| **Learning Context** | `LEARNING_CONTEXT.md`             | [`LEARNING_CONTEXT.md`](./LEARNING_CONTEXT.md)                    | _(inherits root)_                                                 | Subjective study goals, focus areas, and current academic roadmap.                                        |
| **Agent Workspace**  | `.agents/`                        | [`.agents/README.md`](./.agents/README.md)                        | [`.agents/AGENTS.md`](./.agents/AGENTS.md)                        | Agent skills, automated workflows, plugins, and study/execution plans.                                    |

---

## 3. Getting Started

Run workspace tasks from the repository root via `pnpm`:

```bash
# Start the local Docusaurus portal on port 3002
pnpm kb:dev

# Run typecheck, lint, and production build across workspaces
pnpm typecheck
pnpm lint
pnpm kb:build
```

To manage study and execution plans, refer to the [plans directory](./.agents/plans/). For AI agent context and operational guardrails, read the [Root Agent Context](./AGENTS.md).
