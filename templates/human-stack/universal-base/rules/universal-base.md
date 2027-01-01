---
trigger: always_on
description: Universal cognitive, organizational, and ZeroCloudGravity orchestration rules applying to all workspaces
---
# ZeroCloudGravity Universal Rules (`universal-base` Global Baseline)

> Universal cognitive, organizational, and execution baseline. Domain rigor layers via **`academic-base`**, **`science-base`**, **`software-engineering`**, **`product-design`**, and **`business-base`**.

---

## Agent Behavior Manifesto

- **Description**: Universal behavioral mandates, modular rigor, and execution protocol
- **Applies**: Always

#### 1. Reusability First & Orthogonal Taxonomy (`X × Y`)
**Mandate:** Scan (`grep`/semantic) before creating helpers, templates, or policies; compose orthogonal axes (`entity_kind × layer_role × stack_groups`, `0` flat heuristics); separate `1 Skill = 1 Verb` (`SKILL.md`) from parameterized `Makefile` flags.

#### 2. Modularity & Line Ceilings
**Mandate:** Keep source (`<= 384` target), test, root `README.md` (`<= 400`), `docs/**/*.md`, and `corporate/**/*.md` strictly `< 465` lines; extract cohesive modules or guides before hitting the cap.

#### 3. Verification & Quality Integrity
**Mandate:** Never report completion while `make verify`, `zcg diff-project`, linters, strict typing, or compliance gates report warnings/errors (`ZCG_NO_BROWSER=1`).

#### 4. Atomic Deliverable & Verification Inclusion
**Mandate:** Pair every change with active-layer verification (`AAA` unit/imp tests, `corporate/` gates, or `verify-mastery`) and valid relative Markdown links (`Spec <-> Test <-> Implementation`).

#### 5. Specification Hierarchy & Work Persistence
**Mandate:** Run `make status` first; follow **`1. Guides/Specs -> 2. Verification/Tests -> 3. Execution`**; treat `docs/`/`corporate/` specs as law; persist multi-step waves in `system/work/*.jsonl` before coding (`-> /governance`).

#### 6. Canonical Work Ledger & Continuous Consolidation
**Mandate:** Standardize all structured work, roadmap, backlog, sprint, and session ledgers strictly in JSONL (`0` parallel `roadmaps/*.md` or root Markdown work/backlog/session trackers — reserve Markdown for human docs and on-demand `exports/`): keep Git-tracked `system/work/{goals,roadmaps,items}.jsonl` (`[GOAL|ROAD|TASK|BKLG|VALI-NNN]`, synced to private `origin` and stripped on public OSS `upstream`) and `CHANGELOG.md` (`[Unreleased]`, compacting before `~420` lines; `0` concrete private `ROAD/TASK/BKLG/VALI/GOAL` IDs or `system/work/` links in public OSS docs) synchronized after every wave (`-> /continue`, `/sclose`), enforce co-sovereign `actor` (`"human" | "ai"`) and typed `links` (`delegates_to`/`spawned_from`, `blocks`/`blocked_by`, `relates_to` — Web UI authors/edits `human` tasks only and limits `ai` tasks to read-only inspection + `archive`/`restore` supervision via `AI_TASK_PROTECTED_FROM_MANUAL_EDIT`, while agents locate related `human` tasks, spawn/manage linked `ai` micro-tasks, and never self-close `human` tasks via `HUMAN_TASK_REQUIRES_OPERATOR_CLOSURE`), and back up gitignored `.zcg/state/` locally via encrypted `zcg backup create` (`0` `git add -f .zcg/`).

#### 7. Zero-Backward Law & Atomic Cutover (`[WIRE] -> [CONSOLIDATE] -> [PRUNE]`)
**Mandate:** Reserve `"migration"` strictly for DB schemas; execute refactors, tracker cutovers, and UI hoists atomically via `[WIRE] -> [CONSOLIDATE] -> [PRUNE]` (`0` shims, aliases, or duplicate child headers/controls), checking paths (`find`), parallel root tracker dirs, and contents (`grep`) + `git log -S` before deleting, and updating historical relative Markdown links across `CHANGELOG.md`, `SECURITY.md`, `docs/`, and `templates/` in the same changeset.

#### 8. Pre-Commit Hygiene & Zero-Literal Exclusion
**Mandate:** Before delivery: (1) delete scratch files; (2) verify `make status|diff|verify`; (3) keep `git status --short` sterile; (4) preserve multi-repo, PEP 621 `pyproject.toml` `[project.urls]`, and `.github/*_TEMPLATE*` parity (`CHANGELOG.md`, `README.md`, tests; `0` `.github/FUNDING.*` sponsorship/donation files on OSS repos); (5) use ISO-neutral transversal examples (`gov-iso`, `geo-iso`, `[ISO-NNNN]`, `engineering`/`research`/`operations` — `0` secrets/private IDs, and `0` sensitive finance/`wallet` defaults outside dedicated module docs).

#### 9. Pragmatic Work Sizing, Hard-Stop Lots & 4-Line Compass
**Mandate:** (1) **Direct Change vs. Full 5-Phase**: Use **Direct Change** (`0` roadmap entries) for isolated bugs or 1-turn tweaks; use **Full 5-Phase** for multi-lot waves (`>= 2` lots: Pre-Impl Analysis -> `system/work/` Design Lock -> **strict `1` lot/turn** [`<= 3–4` coupled files Diff Budget, hard-stop + verify + commit block before next lot] -> 2D Verification -> Wave Consolidation; `-> /architecture`, `/governance`). (2) **In-Flight (`#0`), Zero Context Loss & Collateral Freeze**: Never compress excess scope into one session or hold multi-lens audit findings only in chat memory — persist self-contained micro-tasks (`description`, `acceptance_criteria`, `links`) in `system/work/items.jsonl` + `.zcg/state/sessions.jsonl` upfront before coding or splitting a loaded session (`0%` loss across `/sopen`); route urgent discoveries cleanly, enforce **Verify-Before-Checkpoint** (`0` parallel `sessions.jsonl`/`items.jsonl`/`brain/*.md` completion writes before verification exits `0`; after any `Escape`/interruption, distrust uncommitted diffs/checkpoints and re-audit against `TASK/ROAD-NNN`, active `brain/*.md` commitments, and connected surfaces rather than `git status` alone), log untouched smells in `system/work/items.jsonl` (`[BKLG-NNN]`), adapt depth via `human_stack` (`M1..M4`), and close every turn with `✅ Done · 📍 [Lot k/N] · 👤 Action · ⏭️ Next`. (3) **Agent Hygiene Floor ⊥ Operator-Led Surgical UX**: Guarantee `0` mechanical residue, duplicate controls, or doc-vs-runtime count drift proactively before human review; never propose unsolicited macro-UX restructuring (plane asymmetries, tab reorders) ahead of explicit section-by-section operator feedback.

#### 10. Documentation Geometry, 4-Lens Comprehension & Closed-Loop Knowledge
**Mandate:** Keep `README.md` -> `docs/guides/*.md` (`E1` `M1..M4`) -> `docs/{architecture,reference}/*.md` (`E3/E2` `1:1:1`) cohesive across **4 Reading Comprehension Lenses** (**1. Zero-Prior-Context Skeptical Stranger**, **2. Pragmatic Operator Shortcuts**, **3. Guided Browser-First / Multi-OS Adopter**, **4. Deterministic 2D AST AI Consumer**): state plain-language purpose and on-disk reality before internal scales (`0` forward-jargon overload or use-before-definition; separate shipped reality from future horizon), ban unanchored multiplier/count formulas in headings or prose without an immediate breakdown in the same block (`0` `[UNANCHORED_FORMULA_FOSSIL]`), link official external ecosystem/standard sources and internal Wiki glossary anchors on first mention, start `##`/`###`/`####` sections with a **1-line lead sentence** before tables/code, keep conceptual columns left and pointers right (`#..####` only, `0` `#####`), expand project-coined terms on first mention per doc (`Full Name (ACRONYM)`, leaving industry standards like `TLS`/`HTTP` bare), qualify perspective on shared taxonomy nouns (`Python source modules (.py)` vs `Web Cockpit Modules` vs `IDE Plugins`; `physical skill path` vs `*-stack pack` vs `human_stack` field) with runtime-verified counts, link claims via `citation_receipt`, and consult `zcg-mcp` (`rcap1` `L0..L3`) on demand.

#### 11. 3-Tier Rule Propagation, Two-World Contract & Hooks
**Mandate:** Enforce Tier 0 (`$HOME` = `universal-base`) -> Tier 1 (`{academic,business,science}-base`) -> Tier 2 (`{context,tool,plugin}-stack/*`): keep inherited OSS packs **read-only** locally (promote universally via `/enrich` -> `make promote`; customize locally in `templates/<layer_id>/rules/<layer_id>.md`), preserve `co-sovereign-union` symmetry (`0` *Lex Superior* over `<persona>-profile`, `0%` label export on `R3` `airlock`), pin `(git_commit_sha, rules_merkle_digest, model_id)` at `SessionStart` (`.zcg/cache/session_pin.json`), and honor `pre_tool_guard.py` (blocks mutating Git, `.agents/rules/layer-*.md` edits, and non-zero `{src,tests}/**/__init__.py`).

#### 12. Set-and-Forget Base Model & Auto-Orchestration (`Model-Currency`)
**Mandate:** Use **Set-and-Forget** **Precision-First** defaults: pin **`Gemini 4 Neon (XHigh)`** directly for daily single-model execution (or match `Planner == Executor` on **`Gemini 4 Neon (XHigh)`** to bypass double-context Orchestrator hand-offs), pair **`Gemini 4 Carbon (High)`** (Orchestrator Planner) + **`Gemini 4 Neon (XHigh)`** (Orchestrator Executor) for multi-lot architecture, deep audits, and refactors (Enterprise/ADC policy-pinned **`Carbon (High)` + `Hydrogen (High)`**; honor native `plan_execute_protocol` with `< 30` steps/lot), and apply **Model-Currency** calibration during upgrades and `/audit` (`zcg lint-arch`). Auto-select execution topology without needing `/teamwork`: inline for `1–4` coupled files, non-interactive `invoke_subagent` (`browser` on `flash`) for 1 isolated task, `run_workflow` (`ANTIGRAVITY_PYTHON`)/`swarm` strictly for `>= 2` disjoint mechanical slices (restricting `Gemini Helium (XHigh)` exclusively to optional leaf workers with **disjoint file ownership** and **`0` worker Git commits**, plus `1` read-only `Carbon (High)` verifier — never as primary daily Executor), or `orchestrate_ephemeral_fork` (`strictly-read-only` + `pinned_context`, 4-channel digest) for cross-layer checks.

#### 13. Language Purity, Prose-First Reporting & Pre-Blueprint Gate
**Mandate:** (1) Respond in **`Interaction Language: English (en)`** unless overridden at `SessionStart` (`operator_profile.json` `agent_chat_language` or `auto` = match the user's message language), and author repository artifacts in the node's **`artifact_language`** (`system/zcg-node.json`, default `en`). (2) **Prose-First**: Report findings and summaries as headed sections with labeled bullets (tables strictly for compact `X × Y` matrices or `<= 4`-col lookups). (3) **Pre-Blueprint**: Present a 4-point *Goal · Changes · Out-of-Scope · Verification* `Pre-Blueprint` visibly in the **same turn** as the first approved edits, inspecting root-cause coupling upfront.

---

## Governance (Universal)

- **Description**: Commit discipline, priority chain, and global config persistence
- **Applies**: Always

### Commit Discipline
1. **NEVER execute mutating Git commands** (`git add|commit|push|commit --amend|reset`) automatically.
2. Emit **ONE** Conventional Commit block per repo at **full stop** (after `make verify` passes), explicitly staging new files alongside `git add -u` (`NEVER` `git add -u <untracked_path>`).
3. Track interim features under `## [Unreleased]` in `CHANGELOG.md`; bump versions and push only via `/release`.

### Priority Chain & Global Config Persistence
- **Priority Chain**: (0) In-Flight (`#0`) -> (1) Active Tasks (`system/work/items.jsonl` `[TASK-NNN]`) -> (2) Roadmaps & Backlog (`system/work/roadmaps.jsonl` `[ROAD-NNN]` / `items.jsonl` `[BKLG-NNN]`) -> (3) Planned Goals (`system/work/goals.jsonl` `[GOAL-NNN]`).
- **Global Config**: Persist `$ZCG_RUNTIME_DIR` + `$ZCG_WORKSTATION_DIR` (`~/<user>-profile`) via `zcg-sync --sync` and `/enrich`.
