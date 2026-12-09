# brysonandtiff-ops — Completion Plan & Build Laws

**Honesty:** North-star language is a plan. Release stays **HOLD** until gates + phone proof on exact SHA. Docs alone never certify GREEN.

This repository follows the S.I.R.E. canonical eight-step build laws:

**FIND → PLAN → BUILD → TEST → SHOW → HARDEN → PROVE → FINISH**

Canonical reference (external):  
[SIRE-CANONICAL_STEP_BUILDING_LAWS.md](https://github.com/brysonandtiff-ops/SIRE/blob/main/docs/engineering-laws/SIRE-CANONICAL_STEP_BUILDING_LAWS.md)

Read this file in **FIND** before mutating.

---

## Product (plain language)

**brysonandtiff-ops** is a **thin organisation meta repository**: a public index of Bryson’s software, systems, and game-development work, plus a curated **`showcase/`** visual audit pack. It is **not** the canonical home for product apps. Product work belongs in the linked product repos (Vishvakarma.OS, DentalStudio.OS, PerthSaver, iCrystal.OS, PRISMAFLOW, Aetheria, SWARMBORN, AETHERFALL, Midnight, S.I.R.E., and others).

Allowed local content in this repo:

- profile `README.md` / docs index
- `showcase/` visual audit media (copied evidence + labeled fresh captures)
- `games/insect-arena/` as a **mirror** of SWARMBORN for quick profile demos — canonical product work stays in [`SWARMBORN`](https://github.com/brysonandtiff-ops/SWARMBORN)

---

## Completion north star

1. `README.md` stays an accurate, current index of public work — no stale “selected” links that misrepresent status.
2. Do not grow accidental monorepo product trees here; keep SWARMBORN canonical in its own repo.
3. Engineering-approach wording stays evidence-honest (historical build ≠ current proof).
4. Cross-links to product repos remain the path for real build/test/release work.
5. `showcase/` stays SHA-honest: gaps are `NO_VISUAL_PROOF`, never invented GREEN.
6. Never invent **GREEN** for products from this meta repo alone.

---

## The eight steps (every change)

| Step | Name | What you do here |
| :---: | :--- | :--- |
| **1** | **FIND** | Exact HEAD SHA; confirm this is meta-only; check README link accuracy |
| **2** | **PLAN** | Docs/index edits only unless owner explicitly expands scope |
| **3** | **BUILD** | Feature branch; touch README/docs — do not invent an app tree |
| **4** | **TEST** | Link/path sanity; no product test suite exists here |
| **5** | **SHOW** | N/A for pure index text unless a published profile page is in scope |
| **6** | **HARDEN** | No secrets; no copied product credentials |
| **7** | **PROVE** | LAW-101 disclosure for substantial index changes |
| **8** | **FINISH** | Commit/push on feature branch; PASS / FAIL / BLOCKED / NOT RUN |

Merge of meta edits still follows owner preference; **product** merge/release remains phone-gated in each product repo.

---

## Ordered next steps

1. Keep the selected-public-work list aligned with real GitHub repos and honest one-line descriptions.
2. Keep `showcase/AUDIT.md` refreshed when major product HEADs move; rebuild with `tools/build_profile_showcase.py` when needed.
3. Point agents and humans to product repos for implementation — do not grow this into a monorepo.
4. When a product’s public status changes (name, URL, retirement), update the index + showcase entry in the same mission.
5. Leave completion plans and evidence inside each product’s own docs; this repo only indexes and audits.
6. Owner phone path for any org-level publication that claims product readiness.

---

## Honest blockers

- **Thin org meta only:** there is no app to “complete” here. Treating this repo as a product build target is a process error.
- **No substitute for product gates:** verifying Vishvakarma, PerthSaver, Midnight, etc. must happen in those repositories with their own tests and evidence.
- **Index drift:** an outdated README can imply a product state that the product repo no longer claims — fix the index or the product docs, do not invent GREEN in either.

---

## Software-building AI autonomy

Authorised cloud agents may run **24/7** on feature branches for **docs/index** maintenance through FIND→FINISH.

- Do not use this repo’s autonomy loop to ship product code.
- Product merge/release stays **phone-gated** in the owning product repository.
- Never invent **GREEN**. `UNKNOWN` = fail-closed.


---

## Dev GO / Lightning / Own model (2026-11-24)

After the ecosystem completion wave merged, every game and software repo keeps these operator commands (run from the S.I.R.E. checkout):

| Command | Purpose |
| :--- | :--- |
| `python -m sire audit-go` | Fleet clean-tree + sync + Git Stop GO audit |
| `python -m sire lightning-team` | Fastest build team + agent roster (DEFINED, not live spawn) |
| `python -m sire axiom train\|status\|exam\|judge` | S.I.R.E. owned AXIOM-1 law model |
| `python -m sire git-stop check` | Merge/hazard stop authority |

Docs in S.I.R.E.: `docs/DEV_GO_CLEAN_AUDIT.md`, `docs/LIGHTNING_FASTEST_BUILD_TEAM.md`, `docs/SIRE_OWN_MODEL_TRAIN.md`.

Status honesty: clean git ≠ Horizon/KRAIT/ChatGPT certified. AXIOM may be `TRAINED_NOT_SEALED` until final exam thresholds PASS.

