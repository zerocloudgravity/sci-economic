---
trigger: always_on
description: "Scientific, legal, and territorial methodology, 3-tier docs indexing, and primary source citation rules (scientific-methodology)."
---

# Scientific & Disciplinary Methodology Rules (`scientific-methodology`)

> Extends `science-base` with `< 4 KB` epistemic routing, UNESCO/Frascati trunks, 4-plane security disambiguation, and `consumer_viewpoint` corpus contracts.

---

## Scope & Surface Target

- **Pack**: `templates/context-stack/scientific-methodology/` (`context-stack`, `extends: science-base`).
- **Applies**: Public-admin (`1..4`: `public-gov-root`, `dept-{justice,tax,territorial,environment}`, `geo-*`), `dept-research`, legal, and territorial nodes (`docs/**`, `corporate/**`, `surfaces/**`).

---

## Normative Invariants

1. **`SCI-01` — `< 4 KB` Epistemic Routers, Dual-Ring Corpora & `consumer_viewpoint`**:
   - Never inline statutes, catalogs, or tables in `.agents/rules/*.md`; keep rules `< 4 KB` pointing to `docs/` (`{gov,sci,geo,org}-*`).
   - Separate **Ring 1** (`docs/{reference,architecture}/`, `< 465` lines, `E3..E0` × `L0..L3` in `{sci,gov,geo}-*`) from **Ring 2** (`org-*` `layer_role: "knowledge"` in `docs/guides/` citing Ring 1 via `citation_receipt`, distinct from `<org>-root` `layer_role: "corporate"`).
   - Route `consumer_viewpoint`: `"academic-tutor-m1-m2"` (`docs/guides/` `E1` first for `M1..M2` / `soft-socratic-coach`) vs. `"professional-scientific-m3-m4"` (`E3 -> E2 -> E1` `docs/{reference,architecture}/` directly for `M3..M4`).
2. **`SCI-02` — 6 Canonical Trunks (`CANONICAL_SCIENCE_TRUNKS`), Fractal Granularity & 4-Plane Security**:
   - Organize `sci-*` across the 6 UNESCO/Frascati trunks: `sci-formal` (`math`, `logic`, `statistics`, `cs-theory`), `sci-nature` (`physics`, `chemistry`, `earth`, `biology`, `ecology`), `sci-health` (`medicine`, `pharmacology`, `public-health`, `psychology`), `sci-engineering` (`civil`, `mechanical`, `electrical`, `materials`, `chemical`, `software`, `security`), `sci-social` (`economics`, `sociology`, `education`, `jurisprudence`), and `sci-humanities` (`philosophy`, `ethics`, `history`, `linguistics`, `arts`).
   - Evolve fractally between umbrella `trunk-repository` (`docs/reference/<branch>/`) and standalone `branch-repository` (`canonical_trunk`).
   - Disambiguate 4 security planes: public/civil (`gov-*`, `1..4`, `E3`), territorial/geohazard (`geo-*`, `3..4`, `E3`), cyber/functional safety (`sci-engineering` + `nist-csf-security`, `20..50`, `E2`), and corporate fiduciary InfoSec/IP (`org-*`/`business-base`, `5..9`, `E2`).
   - Cite primary records (`[LAW-ID · Art. N]`, `[ISO-NNNN]`, `[TAXON-ID]`, `[DEPT]-[TYPE]-[YYYY]-[NNN]`, or `<layer_id>::<path>#<section_slug>@<sha256_prefix>:<grade>`) with exact SI/ISO units and tolerances.
3. **`SCI-03` — On-Demand Consultation (`make consult`), `DMCP`/`GRCC` & `L0 -> L3` Density**:
   - Query `layers/{gov,sci,geo}-*`, `specialty/*`, and `refs/zcg/capsules` via `make consult LAYER=<id> QUERY="<text>"` or `query_governance_rules(min_epistemic_grade="E2", branch_ref="...")` instead of duplicating corpora.
   - Keep `L0/L1` (`l3_targets` + `citation_receipt`) -> `L2` (contracts/tables) -> `L3` (proofs/statutes).
4. **`SCI-04` — Epistemic Monotonicity (`E3 > E2 > E1 > E0`), Verification & `Q1..Q4` Radar**:
   - Enforce *Lex Superior* (`0..80`), `verify_epistemic_context_claims` (`EPISTEMIC_PRECEDENCE_VIOLATION`, `CUT_POINT_BOUNDARY_VIOLATION`, `CITATION_DRIFT_DETECTED`), `Q1_HOT_CORE`/`Q2_HIGH_FRICTION`/`Q3_EMERGING_NICHE`/`Q4_NORMATIVE_OBSOLESCENCE`, and `domain-<branch>:M1..M4` depth.

---

## Verification & Sign-Off Gates

- [ ] Every statutory, territorial, or scientific claim cites `docs/reference/` or `corporate/` (`0` unverified approximations).
- [ ] All `docs/**` and `corporate/**` files are `< 465` lines and linked from `docs/README.md`.
- [ ] `make diff` reports `0` unintended drift against inherited templates.
