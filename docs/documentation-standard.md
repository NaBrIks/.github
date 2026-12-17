# NaBrIks Documentation & ADR Standard

> **Language:** English | [Русский](documentation-standard.ru.md)

This document defines the unified documentation layout, naming convention, and bilingual rules across all public **NaBrIks** repositories.

It adapts the SPLA lifespan-based documentation layout (`agents/documentation.md`, `ADR_20260731_docs_genres-and-naming.md`) to the **NaBrIks** bilingual public-repository requirement.

---

## 1. Core Principle: Separate by Lifespan, Not Topic

Documents are organized by **how long they stay true**, and every dated document declares its genre **twice** — by folder and by filename prefix:

- The **folder** keeps the repository organized.
- The **prefix** keeps the document's meaning clear outside its folder (in search results, `git diff`, PR file lists, and cross-links).

---

## 2. Folders, Genres, and Languages

| Path | Prefix | Language | Contents | Lifecycle |
|---|---|---|---|---|
| `agents/` | — | **English only** | Agent-facing rules: current architecture, UI constraints, localization, release/build contracts, documentation rules | Must match the current code; a mismatch is a bug |
| `docs/adr/` | `ADR_` | `.md` (EN) + `.ru.md` (RU) | Architectural Decision Records: context, decision, consequences, rejected alternatives | **Immutable** once accepted |
| `docs/plans/` | `PLAN_` | `.md` (EN) + `.ru.md` (RU) | Work plans with explicit status (`in progress` / `closed`) | Edited while active, marked `closed` when done |
| `docs/ideas/` | `IDEA_` | `.md` (EN) + `.ru.md` (RU) | Early ideas, proposals, and exploration notes | Becomes a `PLAN_` / `ADR_` or is retired |
| `docs/reviews/` | `REVIEW_` | `.md` (EN) + `.ru.md` (RU) | Point-in-time code audits and verification snapshots (outside-eye reviews) | **Immutable** once recorded |
| `docs/` | `readme_` | `.md` (EN) + `.ru.md` (RU) | Living user- and developer-facing guides (`docs/README.md` / `docs/README.ru.md` as index) | Edited to stay accurate |

**Exception:** Embedded runtime help shipped inside product modules (for example, `locales/{en,ru}/docs/<typeId>.md` in `NaSeqMen` nodes) remains in module resources rather than `docs/`.

---

## 3. File Naming & Collision Rules

Dated records (`docs/adr/`, `docs/plans/`, `docs/ideas/`, `docs/reviews/`) use:

```text
GENRE_YYYYMMDD_<zone>_<short-name>.md
GENRE_YYYYMMDD_<zone>_<short-name>.ru.md
```

- **Same-day collisions:** Use a `-2`, `-3`, ... suffix on the date (`YYYYMMDD-2`, `YYYYMMDD-3`). Always check the next free slot across **`git log --all`**, not only the current branch, so parallel branches do not silently collide.
- **Closed `<zone>` list per project:** Each project defines a closed list of `<zone>` values derived from its subsystems/namespaces (always including `docs`). New zones are added only by updating the project's `agents/documentation.md` and documentation ADR, never ad hoc.
- **`<short-name>`:** Two to four lowercase hyphenated words.
- **No `DESIGN`:** The word `DESIGN` must **never** be used in filenames or document genres. Separate *why* (`ADR_`), *how it works now* (`agents/`, `readme_`), and *what we will do* (`PLAN_`).
- **History preservation:** Always rename or move tracked documentation using `git mv`.

---

## 4. Bilingual Pairing (`.md` + `.ru.md`)

For all human-facing documentation in `docs/`:

1. English uses `<stem>.md`; Russian uses `<stem>.ru.md` with the **exact same base filename stem**.
2. Both files must include mutual language links at the top (`English` / `Русский`).
3. Keep both language versions synchronized when updating `docs/plans/`, `docs/ideas/`, `docs/readme_*`, or adding `docs/adr/` / `docs/reviews/`.
4. **`agents/` remains English-only**, because `agents/*.md` enters LLM prompts directly. If a human-facing Russian explanation of a rule is needed, place it in `docs/readme_<topic>.ru.md` paired with `docs/readme_<topic>.md`.

---

## 5. Mandatory Rules for Agents & Maintainers

1. **Never edit an accepted `ADR_` or a `REVIEW_`.** If a decision changes, write a new `ADR_` and add a single line in the old one: `Superseded by ADR_YYYYMMDD_<zone>_<short-name>.md`.
2. **Status lines:** Only `ADR_` (`accepted` / `superseded by ...`) and `PLAN_` (`in progress` / `closed`) carry a status line.
3. **Keep `agents/` synchronized with code:** If a code change alters behavior, architecture, localization, UI standards, or build/release contracts governed by `agents/*.md`, update the matching `agents/` file in the **same change**.
4. **Public repository hygiene:** Never commit personal local filesystem paths, real device hardware IDs, LAN topology, or credentials in documentation, fixtures, or examples.
