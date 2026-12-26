<context-hierarchy>
  <parent src="../../AGENTS.md" type="global-rules" />
  <parent src="../AGENTS.md" type="bounded-context-rules" />
</context-hierarchy>

# Collections Workspace Agent Context Router (`@academic-lab/collections`)

Layer-3 context router for `@academic-lab/collections`, storing modular `pt-BR` MDX documentation and blog collections dynamically consumed by Docusaurus portal applications.

## Verification Commands (Commands-First)

```bash
pnpm --filter @academic-lab/collections lint
pnpm kb:build
```

## Architectural Boundaries & Ubiquitous Language

- **Content SSOT**: Isolates educational MDX content from website plumbing; collections are imported dynamically via subpath exports defined in [`package.json`](./package.json).
- **Diataxis Quadrant Taxonomy**: Documentation collections under `docs/` MUST partition content across `explanation/`, `guides/`, `reference/`, and `tutorials/` with `_category_.json` metadata.

## Navigation Table

| Structural Unit             | Path                                             | Responsibility                                                       |
| :-------------------------- | :----------------------------------------------- | :------------------------------------------------------------------- |
| **Package Documentation**   | [`README.md`](./README.md)                       | Collection layout and MDX authoring standards.                       |
| **Primary Docs Collection** | [`docs/docs-main/`](./docs/docs-main/)           | Main academic documentation across the four Diataxis quadrants.      |
| **Community Collection**    | [`docs/community-main/`](./docs/community-main/) | Community guidelines, study ethics, and academic roadmap.            |
| **Main Blog Collection**    | [`blogs/blog-main/`](./blogs/blog-main/)         | Technical blog articles with author and tag configurations.          |
| **Package Manifest**        | [`package.json`](./package.json)                 | Workspace subpath exports (`./docs/*`, `./blogs/*`) and lint script. |

## Operational & Security Guardrails

- **MDX & Language Policy**: All educational files under `docs/` and `blogs/` MUST use `.mdx` extensions and be written natively in `pt-BR`.
- **Layer 4+ Prohibition**: Never create child `AGENTS.md` or boilerplate `README.md` inside Diataxis quadrant folders; keep `overview.mdx`, `intro.mdx`, and `_category_.json` clean.

## Required Skills

- `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`, `router-architect`.
