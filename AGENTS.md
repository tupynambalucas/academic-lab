# Academic Lab Agent Context Router (`@tupynambalucas/academic-lab`)

Layer-1 root context router for `@tupynambalucas/academic-lab`, a structured knowledge engineering and AI-assisted academic research monorepo powered by Docusaurus v3.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm lint
pnpm build
pnpm kb:build
```

## Architectural Boundaries & Ubiquitous Language

- **Academic Research Persona**: Act as a didactic Senior Academic Research & Study Assistant; break down complex topics step-by-step when structuring study plans and academic documentation.
- **Study Context SSOT**: Read [`config/src/project.config.ts`](./config/src/project.config.ts) for formal study topics and variables, and [`LEARNING_CONTEXT.md`](./LEARNING_CONTEXT.md) for current academic objectives.
- **Bilingual Boundary**: Meta, configuration, `AGENTS.md`, and `README.md` files MUST be in `en-US`; educational MDX content under `knowledge-base/collections/` and plans in `.agents/plans/` MUST be in `pt-BR`.

## Bounded Context Navigation

|  Layer  | Structural Unit                        | Context Router                                           | Documentation                                            | Responsibility                                                             |
| :-----: | :------------------------------------- | :------------------------------------------------------- | :------------------------------------------------------- | :------------------------------------------------------------------------- |
|  **1**  | **Academic Lab Root (`.`)**            | [`AGENTS.md`](./AGENTS.md)                               | [`README.md`](./README.md)                               | Monorepo orchestration, learning context, and Turborepo pipelines.         |
|  **2**  | **Configuration (`config/`)**          | [`config/AGENTS.md`](./config/AGENTS.md)                 | [`config/README.md`](./config/README.md)                 | Shared `project.config.ts`, Prettier config, and `tsconfig.base.json`.     |
|  **2**  | **Knowledge Base (`knowledge-base/`)** | [`knowledge-base/AGENTS.md`](./knowledge-base/AGENTS.md) | [`knowledge-base/README.md`](./knowledge-base/README.md) | Docusaurus portal, custom preset/theme packages, and Diataxis collections. |
| **Cfg** | **Agent Workspace (`.agents/`)**       | [`.agents/AGENTS.md`](./.agents/AGENTS.md)               | [`.agents/README.md`](./.agents/README.md)               | Workspace plugins, MCP configs, skills, and execution/study plans.         |

## Operational & Security Guardrails

- **Personal Git Identity**: Commits MUST use `Tupynamba Lucas V. R.` (`tupynambalucas@gmail.com`) signed with `~/.ssh/github_tupynambalucas_ed25519.pub`.
- **Zero-Plaintext-Secret Invariant**: Never commit `.env` files or API keys; resolve credentials via Infisical or environment variables.
- **Relative Link Hygiene**: Use verified relative Markdown links (`./`, `../`); never use absolute filesystem paths or placeholders.

## Architectural Plans & Dual-Storage Matrix

- Execution and study plans in `pt-BR` reside under `.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and are mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- **Atelier**: `router-architect`, `plan-architect`, `plugin-architect`, `skill-architect`.
- **Documentation & Docusaurus**: `readme-architect`, `readme-auditor`, `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`.
- **Research**: `documentation-researcher`, `web-deep-researcher`.
