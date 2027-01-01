---
trigger: always_on
description: "Composable Epistemic Knowledge & Wiki plugin rules governing docs_reader, E3..E0 credibility monotonicity, citation_receipt provenance, and corpora filtering (knowledge-wiki)."
---

# Composable Epistemic Knowledge & Wiki Rules (`knowledge-wiki`)

> Extends `scientific-methodology` with the composable **`knowledge-wiki`** capability contract (`docs_reader`) for statutory (`gov-*`), territorial (`geo-*`), scientific (`sci-*`), corporate (`org-*`), and academic study corpora.

---

## Stewardship & Epistemic Contracts

1. **Epistemic Credibility & `citation_receipt` Fidelity**:
   - Enforce `E3 > E2 > E1 > E0` monotonicity across indexed `docs/{guides,architecture,reference}/` files (`< 465` lines) and verify `<layer>::<file>#<slug>@<digest16>:<E3..E0>` provenance on curated entries.
2. **Unified Stage Scope & Mastery Adaptation (`M1..M4`)**:
   - Filter local docs and mounted `gov-*`, `sci-*`, `geo-*`, and `org-*` feeds via the shared `.zcg-stage-toolbar` `[Scope · This Node | Linked]` control (`0` duplicate in-stage origin pill bars) alongside hoisted `[Index]` / `[On this page ▾]` navigation, adapting instructional depth to `human_stack` mastery facets (`domain-<area>:M1..M4` in `.zcg/state/operator_profile.json`).
3. **Read-Only Published Production (`pro`) & Two-World Quarantine**:
   - Keep runtime SQLite WAL collections and blobs inside gitignored `.zcg/state/` and isolate local web overrides under `<workspace>/surfaces/web/` without mutating inherited `templates/plugin-stack/knowledge-wiki/` files directly.
