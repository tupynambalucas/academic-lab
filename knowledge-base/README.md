# Knowledge Base Platform (`academic-lab/knowledge-base`)

The Knowledge Base bounded context orchestrates academic documentation collections, custom Docusaurus extensions, and the main portal website for Academic Lab.

---

## 1. Architecture & Navigation

This workspace separates content authoring from site rendering through modular collections and a custom preset:

| Package / Unit      | Documentation                                              | Agent Context                                              | Role                                                                 |
| :------------------ | :--------------------------------------------------------- | :--------------------------------------------------------- | :------------------------------------------------------------------- |
| **Collections**     | [`collections/README.md`](./collections/README.md)         | [`collections/AGENTS.md`](./collections/AGENTS.md)         | Modular documentation and blog collections organized by topic.       |
| **Preset**          | [`packages/preset/README.md`](./packages/preset/README.md) | [`packages/preset/AGENTS.md`](./packages/preset/AGENTS.md) | Custom Docusaurus preset that dynamically resolves collection paths. |
| **Theme**           | [`packages/theme/README.md`](./packages/theme/README.md)   | [`packages/theme/AGENTS.md`](./packages/theme/AGENTS.md)   | Reusable presentation theme, Infima tokens, and custom stylesheets.  |
| **Main Portal App** | [`apps/main/README.md`](./apps/main/README.md)             | [`apps/main/AGENTS.md`](./apps/main/AGENTS.md)             | Primary Docusaurus documentation portal application.                 |

---

## 2. Core Principles

1. **Modular Collections**: Documentation (`collections/docs/`) and blogs (`collections/blogs/`) are isolated from website plumbing.
2. **Dynamic Resolution**: Applications configure collection instances by name (e.g., `docs-main`), automatically mapped by `@academic-lab/preset`.
3. **Diataxis Framework**: Technical documentation follows the four quadrants (explanation, guides, reference, and tutorials).
4. **Bilingual Standard**: English (`en-US`) for meta and architecture files; Brazilian Portuguese (`pt-BR`) for educational and academic content.
