<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Knowledge Base Agent Context Router (`academic-lab/knowledge-base`)

Layer-2 bounded context router for `knowledge-base/`, coordinating modular `pt-BR` documentation and blog collections, custom Docusaurus preset and theme packages, and the primary portal application.

## Verification Commands (Commands-First)

```bash
pnpm kb:typecheck
pnpm kb:lint
pnpm kb:build
```

## Architectural Boundaries & Ubiquitous Language

- **Content vs. Plumbing Separation**: Raw MDX educational content resides exclusively in [`collections/`](./collections/); portal apps under `apps/` handle compilation and presentation only.
- **Dynamic Collection Resolution**: Portal apps declare collections by name (e.g., `docs-main`, `blog-main`), which `@academic-lab/preset` resolves dynamically from `collections/`.
- **Diataxis & Bilingual Policy**: Academic content in `collections/` is authored in `pt-BR` across the four Diataxis quadrants; all `AGENTS.md`, `README.md`, and TypeScript code remain in `en-US`.

## Bounded Context Navigation

| Layer | Structural Unit                  | Context Router                                             | Documentation                                              | Responsibility                                                        |
| :---: | :------------------------------- | :--------------------------------------------------------- | :--------------------------------------------------------- | :-------------------------------------------------------------------- |
| **2** | **Knowledge Base Root (`.`)**    | [`AGENTS.md`](./AGENTS.md)                                 | [`README.md`](./README.md)                                 | Bounded context coordination for Docusaurus collections and packages. |
| **3** | **Collections (`collections/`)** | [`collections/AGENTS.md`](./collections/AGENTS.md)         | [`collections/README.md`](./collections/README.md)         | Modular `pt-BR` MDX documentation and blog collections.               |
| **3** | **Preset (`packages/preset/`)**  | [`packages/preset/AGENTS.md`](./packages/preset/AGENTS.md) | [`packages/preset/README.md`](./packages/preset/README.md) | Custom Docusaurus preset resolving collections and remark plugins.    |
| **3** | **Theme (`packages/theme/`)**    | [`packages/theme/AGENTS.md`](./packages/theme/AGENTS.md)   | [`packages/theme/README.md`](./packages/theme/README.md)   | Custom Docusaurus theme plugin and Infima/Tailwind design tokens.     |
| **3** | **Main App (`apps/main/`)**      | [`apps/main/AGENTS.md`](./apps/main/AGENTS.md)             | [`apps/main/README.md`](./apps/main/README.md)             | Primary Docusaurus portal application (`@academic-lab/app-main`).     |

## Operational & Security Guardrails

- **Strict MDX Compliance**: Validate all MDX changes with `pnpm kb:build` to catch broken internal links and MDX v3 parser errors.
- **Zero-Emoji & Relative Links**: Maintain zero emojis, zero placeholders, and verified relative paths across all documentation and code.

## Architectural Plans & Dual-Storage Matrix

- Execution and study plans in `pt-BR` reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` and are mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`, `router-architect`, `readme-architect`.
