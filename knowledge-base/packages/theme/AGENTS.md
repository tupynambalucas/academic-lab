<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Theme Package Agent Context Router (`@academic-lab/theme`)

Layer-3 context router for `@academic-lab/theme`, implementing the custom Docusaurus theme plugin, centralized Infima design tokens, and Tailwind utilities for Academic Lab.

## Verification Commands (Commands-First)

```bash
pnpm --filter @academic-lab/theme typecheck
pnpm --filter @academic-lab/theme lint
pnpm --filter @academic-lab/theme build
```

## Architectural Boundaries & Ubiquitous Language

- **Thin Orchestrator Pattern**: Unmodified UI components resolve directly from `@docusaurus/theme-classic`; shadow components in [`src/theme/`](./src/theme/) only when customization is explicitly required.
- **Self-Contained Styling**: Infima CSS tokens and Tailwind v4 utilities are consolidated in [`src/css/custom.css`](./src/css/custom.css) with zero external asset dependencies.

## Navigation Table

| Structural Unit             | Path                                         | Responsibility                                                     |
| :-------------------------- | :------------------------------------------- | :----------------------------------------------------------------- |
| **Package Documentation**   | [`README.md`](./README.md)                   | Thin Orchestrator architecture and preset auto-injection overview. |
| **Theme Plugin Entrypoint** | [`src/index.ts`](./src/index.ts)             | Validates theme options and exposes shadowed components.           |
| **Design Tokens & Styles**  | [`src/css/custom.css`](./src/css/custom.css) | Centralized Infima CSS variables and Tailwind utilities.           |
| **Component Shadowing**     | [`src/theme/`](./src/theme/)                 | Targeted overrides for classic Docusaurus UI components.           |

## Operational & Security Guardrails

- **Upstream Validator Chaining**: Always chain theme configuration validation with upstream `@docusaurus/theme-classic` validators.
- **Zero External Asset Coupling**: Never introduce broken relative asset URLs or external CDN dependencies inside `src/css/custom.css`.

## Required Skills

- `docusaurus-architect`, `docusaurus-auditor`, `router-architect`, `readme-architect`.
