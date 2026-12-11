# Changelog — writing-topic-generation

Version history for the **writing-topic-generation** skill.

**Versioning rule:** each modification bumps the version to the next whole
number, updates line 1 of `VERSION`, and adds an entry at the top of this
history recording the version, the date, **what changed**, and **the reason**.
`VERSION` and `CHANGELOG.md` both live in the skill's root directory.

---

## v4.0 — 2026-11-29

**What changed:** the Review (`references/slate.md`) counts thesis families
from the ledger's new Family column and the `proxy` share, classifying rows
without a Family cell from their verbatim theses so the first Review has a
baseline. A new flag fires when `proxy` theses pass 25% of the month's rows,
the Steer paragraph gains an example for resting measurement theses, and the
splint for a repeated `proxy` flag is the cooldown in `dmf-story-brief`'s
`ledger.md`. Released with dmf-story-brief v7.0.

**Why:** the editor asked for the Goodhart tilt in the automated route's themes
to be measured and steered (29 Nov 2026). The Review is where the route's
variety is counted, and the Steer note is how it is corrected without a quota.

---

## v3.0 — 2026-11-24

**What changed:** a Slate mode for the automated route, per the DMF Freshness
Rework design and the editor's calls of 24 Nov 2026. Released with
dmf-story-brief v6.0, dmf-story v15.0, dmf-substack-publish v7.0 and
dmf-story-tracker-update v5.0.

1. **Slate mode** (`references/slate.md`, new): about 40 rows in seven lanes
   (Core 12, Gaps 6, Calendar 5, Discourse 6, Curiosities 6, Revisits 3, Arc
   seeds 0 to 2), each row with a seed, a source and date, and a use-by date;
   house tags get one row per slot, so `foom` may hold several; `cats` never
   appears. Output `DMF_Topic_Slate_<YYYYMMDD>.md`, never edited.
2. **The Review**, first step of every slate: counts the ledger's Runs (v6)
   rows by lane, engine, form, voice, cast, spark source, region, ending and
   AI share; flags a collapse at the thresholds the design set; responds by
   moving lane sizes and writing a Steer paragraph; names the splint when a
   flag repeats. Its Variety section replaces the ledger's stale Distribution
   heading.
3. **The Discourse method** without LessWrong's disallowed `/allPosts`: the
   agent API's curated, home and latest routes, sorted locally by karma per
   day.
4. **Modes table** in SKILL.md; a scheduled run that names no mode scores any
   unscored forecast and writes a slate, recording a stale tracker in the
   header. The Score procedure moved verbatim to `references/score.md`.
5. **Reads added:** `DMF_Brief_Ledger.md` (read-only) and the outside sources
   whose routes live in `dmf-story-brief`'s `references/intake.md`.
6. **Invariants:** a written slate is never edited; `cats` is never a slate
   row; slates carry the ledger's `mtimeMs` beside the tracker's.

**Why:** the forecast models the publication's past, and the brief took its
lowest eligible rank, so the automated route kept returning to where the
publication already lives. A menu of seeded options from seven lanes, steered
by a monthly measurement, lets the daily run choose instead.

**Unchanged on purpose:** Forecast and Score modes and the forecast format,
for the editor's hand use; the read-only workbook; whole-tag semantics; "no
false precision".

## v2.0 — 2026-11-22

**What changed:**

1. **Style rules** are no longer restated; the section points to
   `dmf-story`'s Style Rules. "No false precision" stays here as this skill's
   own rule.
2. **Invariant added:** a written forecast is never edited, because
   `dmf-story-brief` v3.0 records spent topics only in its ledger. Score mode
   is unaffected (it never read the strikethroughs or `Spent:` lines).
3. **Derived-artifact note** no longer cites the tracker skill's old
   "regenerate everything derived" invariant, which changed in
   `dmf-story-tracker-update` v3.0.
4. **Versioning** moved from an inline changelog in SKILL.md to root
   `VERSION` and `CHANGELOG.md`.

**Why:** DMF ecosystem simplification of 2026-11-22: one home for the house
prose rules, one record of spent topics, one versioning convention.

## v1.0 — 2026-09-12

Initial version, generalized from a 50-topic forecast run against the 568-row
tracker. Established the slot-math method, the gap-analysis probe list, the
provenance stamp and the scoring loop with `dmf-story-tracker-update`.
