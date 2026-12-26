<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Configuration Workspace Agent Context Router (`@academic-lab/config`)

Layer-2 bounded context router for `@academic-lab/config`, the programmatic Single Source of Truth for Academic Lab metadata, Prettier formatting rules, and base TypeScript compiler settings.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm lint
```

## Architectural Boundaries & Ubiquitous Language

- **Leaf Configuration Package**: `@academic-lab/config` is a zero-internal-dependency base package consumed by all sibling workspaces via workspace subpath exports.
- **Metadata SSOT**: [`src/project.config.ts`](./src/project.config.ts) is the canonical programmatic source for researcher metadata, formal study topics, and portal site variables.

## Navigation Table

| Structural Unit           | Path                                                 | Responsibility                                                                        |
| :------------------------ | :--------------------------------------------------- | :------------------------------------------------------------------------------------ |
| **Package Documentation** | [`README.md`](./README.md)                           | Overview, file inventory, and workspace consumption examples.                         |
| **Project Metadata**      | [`src/project.config.ts`](./src/project.config.ts)   | Typed project metadata, researcher identity, and study variables.                     |
| **Prettier Standards**    | [`src/prettierrc.json`](./src/prettierrc.json)       | Monorepo formatting rules paired with [`src/.prettierignore`](./src/.prettierignore). |
| **TypeScript Base**       | [`src/tsconfig.base.json`](./src/tsconfig.base.json) | Shared compiler options inherited by all workspace packages.                          |
| **Package Manifest**      | [`package.json`](./package.json)                     | Subpath exports map for configuration assets.                                         |

## Operational & Security Guardrails

- **Strong Typing & Dual Exports**: Keep configuration objects strongly typed and export both named and default objects.
- **Zero Internal Dependencies**: MUST NOT add dependencies on other internal monorepo packages to prevent circular build graphs.
- **Author Attribution**: Keep researcher values aligned with Lucas Tupynamba and Academic Lab.

## Architectural Plans & Dual-Storage Matrix

- Execution plans in `pt-BR` reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and are mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `router-architect`, `readme-architect`, `tsconfig-project-refs`.
