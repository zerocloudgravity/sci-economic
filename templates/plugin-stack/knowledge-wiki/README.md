# `knowledge-wiki` (`plugin-stack`) — Composable Epistemic Knowledge & Wiki Module

> Composable `plugin-stack` module extending `scientific-methodology` that activates `docs_reader` for epistemic `E3..E0` documentation browsing, `citation_receipt` provenance, `M1..M4` study guides, and scope-driven Corpora browsing.

---

## 1. Template Identity & Service Contract (`template.json` & `service_contract.json`)

The following table summarizes the canonical metadata declared in [`template.json`](template.json), [`assets/service_contract.json`](assets/service_contract.json), and [`rules/knowledge-wiki.md`](rules/knowledge-wiki.md):

| Attribute | Canonical Value | Verification & Runtime Role |
| :--- | :--- | :--- |
| **`name`** | `knowledge-wiki` | Composable plugin in `CANONICAL_STARTER_TEMPLATES` and `PLUGIN_STACK_CATALOG` |
| **`stack_group`** | `plugin-stack` | Composable Functional Capability Module Axis |
| **`extends`** | `"scientific-methodology"` | Enforces `E3 > E2 > E1 > E0` credibility hierarchy and `citation_receipt` anchors |
| **`enabled_modules`** | `docs_reader` | Declares Epistemic Wiki, Docs & Corpora workspace capability |
| **`service_contract`** | [`assets/service_contract.json`](assets/service_contract.json) | Declares `enabled_modules`, `web_templates`, `web_static`, and data scopes |
| **`web_assets`** | [`web/templates/index.html`](web/templates/index.html) · [`web/static/css/plugin.css`](web/static/css/plugin.css) | Zero-build Native ASGI `/dashboard` shell and `#2dd4bf` epistemic accent tokens |
| **`rules_file`** | [`rules/knowledge-wiki.md`](rules/knowledge-wiki.md) | Projected to `.agents/plugins/knowledge-wiki/rules/AGENTS.md` (with `plugin.json` & `.agents/assets/knowledge-wiki/service_contract.json`): epistemic monotonicity, `M1..M4` study progression, and Two-World quarantine |

---

## 2. Core Composable Capabilities

The `knowledge-wiki` plugin serves both dedicated `gov-*`/`sci-*`/`geo-*`/`org-*` knowledge nodes and any personal or enterprise node mounting documentation or academic study tracks:

1. **2-Column Epistemic Reader & Scope-Driven Corpora (`docs_reader`)**: Renders indexed `docs/{guides,architecture,reference}/` pages and mounted `gov-*`/`sci-*`/`geo-*`/`org-*` corpora inside a 2-column Explorer + Article stage driven directly by `.zcg-stage-toolbar`'s `[Scope · This Node | Linked]` plus hoisted `[Index]` and `[On this page ▾]` controls.
2. **Adaptive Mastery & `citation_receipt` Provenance**: Links normative claims to verified `<layer>::<file>#<slug>@<digest16>:<E3..E0>` receipts and adapts study guides to `human_stack` (`M1..M4`) facets.

---

## 3. Mounting & Cross-References

Activate `knowledge-wiki` in `system/zcg-node.json` under `enabled_plugins` or `default_stack_templates` and synchronize:

```bash
zcg sync-layer /path/to/knowledge-node
```

- **Parent Context Stack**: [`templates/context-stack/scientific-methodology/README.md`](../../context-stack/scientific-methodology/README.md)
- **Cockpit Architecture**: [`docs/architecture/04_cockpit_and_intranet_surfaces.md`](../../../docs/architecture/04_cockpit_and_intranet_surfaces.md)
- **Catalog Reference**: [`docs/reference/01_stack_and_plugin_matrix.md`](../../../docs/reference/01_stack_and_plugin_matrix.md)
