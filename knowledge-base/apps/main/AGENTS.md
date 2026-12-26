<context-hierarchy>
  <parent src="../../../AGENTS.md" type="global-rules" />
  <parent src="../../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Main Portal Application Agent Context Router (`@academic-lab/app-main`)

Layer-3 context router for `@academic-lab/app-main`, the primary Docusaurus portal website for Academic Lab consuming dynamic collections via `@academic-lab/preset` and `@academic-lab/theme`.

## Verification Commands (Commands-First)

```bash
pnpm --filter @academic-lab/app-main typecheck
pnpm --filter @academic-lab/app-main lint
pnpm --filter @academic-lab/app-main build
```

## Architectural Boundaries & Ubiquitous Language

- **Presentation-Only Shell**: Strictly a compilation and rendering shell; raw MDX documentation and blog articles MUST NOT be authored here (all content resides in `../../collections/`).
- **Dynamic Collection Binding**: Docs and blogs are wired by collection name (e.g., `collection: 'docs-main'`, `collection: 'blog-main'`) in [`docusaurus.config.ts`](./docusaurus.config.ts) with `defaultLocale: 'pt-BR'`.

## Navigation Table

| Structural Unit           | Path                                             | Responsibility                                                         |
| :------------------------ | :----------------------------------------------- | :--------------------------------------------------------------------- |
| **Package Documentation** | [`README.md`](./README.md)                       | Architecture, collection wiring, and local development commands.       |
| **Site Configuration**    | [`docusaurus.config.ts`](./docusaurus.config.ts) | Wires `@academic-lab/preset`, theme, and dynamic collection plugins.   |
| **Landing Page**          | [`src/pages/index.tsx`](./src/pages/index.tsx)   | Didactic home page template rendering project and researcher metadata. |
| **Package Manifest**      | [`package.json`](./package.json)                 | Workspace dependencies and Docusaurus CLI scripts.                     |

## Operational & Security Guardrails

- **No Static Asset Drift**: Never reference deleted studio assets or missing `static/` paths in config or pages.
- **Template Cleanliness**: Keep custom React pages minimal and didactic; delegate content to `collections/` and styling to `@academic-lab/theme`.

## Required Skills

- `docusaurus-architect`, `docusaurus-auditor`, `router-architect`, `readme-architect`.
