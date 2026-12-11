---
name: writing-topic-generation
description: "Builds the monthly DMF topic slate for the automated route (about 40 topics in seven lanes, each with a seed, a source and a use-by date, opened by a Review of last month's variety), forecasts the next 30 most likely topics for Daily Micro Fiction from the story tracker's own base rates, recency, calendar anchors and gap analysis, and scores past forecasts against what actually published. Use for the monthly scheduled topic run, and whenever the user asks what to write about next, wants topic or story ideas, an editorial calendar, or a read on what the publication has never covered. Trigger on casual phrasings too: \"what should I write next,\" \"give me topic ideas,\" \"I'm out of ideas,\" \"what haven't I written about,\" \"what's coming up,\" \"did my forecast hold up.\""
---

# Writing Topic Generation

Two products, both derived from `DMF_Story_Tracker.xlsx` rather than from
intuition. The **slate** is the automated route's monthly menu: about 40
topics, each with a seed and a source, that `dmf-story-brief` collides with
fresh sparks and the cast. The **forecast** is a ranked prediction of the
**next 30 topics** the publication is most likely to publish, for the editor's
own planning, scored later against what ran.

| Mode | When | Output |
| --- | --- | --- |
| **Slate** | The monthly scheduled run, or on request | `DMF_Topic_Slate_<YYYYMMDD>.md`; procedure in `references/slate.md` |
| **Review** | First step of every Slate run | The slate's Variety and Steer sections (`references/slate.md`) |
| **Forecast** | On request ("what should I write next") | `DMF_Topic_Forecast_<N>_<YYYYMMDD>.md`; the procedure below |
| **Score** | On request, or in the monthly run when an unscored forecast exists | A scorecard; `references/score.md` |

**A scheduled run that names no mode** scores any unscored forecast, then
writes a slate. Nobody is present to ask, so a stale tracker is recorded in the
header and the run proceeds.

**Default N is 30** for a forecast. The user may ask for another number; the
method is unchanged, only the slot math rescales.

## Relationship to dmf-story-tracker-update

This skill is the tracker's downstream consumer. It reads, and never writes, the
workbook.

- **Freshness gates the run.** Compare the tracker's newest row date to today. A
  gap wider than seven days means the earliest forecast slots are already spent
  and the forecast will be wrong at the top. Say so, and offer to run
  `dmf-story-tracker-update` first. Proceed on a stale tracker only if the user
  declines, and then record the gap in the output header.
- **Never edit the workbook.** That skill's invariant is that the tracker is
  regenerated, never hand-edited. Do not add a sheet, do not call openpyxl's
  `insert_rows`, do not touch the Summary formulas. The forecast is a sibling
  `.md` file, not a tab.
- **The forecast and the slate are derived artifacts.** One whose stamp
  predates the tracker's newest row is stale by definition.
- **Profiling depth is the input quality.** Gap analysis reads Notes, Setting
  and Characters, so unprofiled rows are invisible to it beyond their bare tag.
  When the tracker's profiling backlog is non-trivial, say which part of the
  catalogue the gap analysis could not see.
- **Handoff downstream.** The slate feeds `dmf-story-brief`, which reads it
  daily and spends rows in its ledger. A forecast topic the editor picks
  becomes the Thesis input to `dmf-story`. Do not draft the story here.
- **The ledger is read, never written.** Slate mode stages
  `DMF_Brief_Ledger.md` for the Review; `dmf-story-brief` owns it.

## Shared column contract

From the Story Tracker sheet, data from row 5 down.

| Col | Header | Use here |
| --- | --- | --- |
| B | `Date` | Cadence, recency, seasonality |
| C | `Title` | Keyword probing for gap analysis |
| D | `Topic` | The primary signal |
| G | `Word Count` | Ignored |
| H, I, J, K | Profile columns | Semantic gap analysis |

**Split `Topic` on semicolons.** The Summary sheet's tag counts match on whole
tags, so `cats; foom` counts once under each. Exact-string matching undercounts
`foom` by roughly five and will quietly distort the whole slot allocation.

## Style rules

`dmf-story`'s Style Rules section governs every rationale this skill writes.
One rule is this skill's own: **no false precision.** Probabilities are round
betting lines. Say so.

## Forecast procedure

### 1. Stage and gate

Stage the workbook from the DMF working folder (the folder the task attaches,
or the path in `dmf-substack-publish/references/queue.md`) and record the returned
`mtimeMs`; it becomes the forecast's provenance stamp. Read the newest row date
and the row count. Apply the freshness gate above.

### 2. Fix the window

Compute posts per day over the current calendar year, dividing by elapsed days
rather than by month count, since the newest month is partial. N divided by that
rate gives the window in days. Name every fixed-date anchor that falls inside
it: holidays, elections, awards announcements, sporting finals, the clock
change, equinoxes. The calendar does much of the forecasting, and unlike the
rest of the method it is knowable in advance.

### 3. Establish base rates

Compute and report:

- Distinct tag strings against total rows.
- **Brand-new tag rate** over the last 100 and last 50 posts. This is the single
  most load-bearing figure in the method.
- For each tag with four or more lifetime uses: lifetime share, current-year
  share, and trailing-quarter share.

### 4. Allocate the slots

House tags get counts, not ranks. For each, blend the lifetime share with the
trailing-quarter share and multiply by N. Fill the remainder with warm repeats
and brand-new tags in the ratio the brand-new rate implies.

Worked example at N=30, on the August 2026 corpus:

| Block | Slots | Derivation |
| --- | ---: | --- |
| `foom` | 5 | 13.9% lifetime blended with 27.8% trailing quarter |
| `cats` | 2 | 6% lifetime |
| `benchmarking` | 1 | roughly monthly when active |
| `Ukraine` | 1 | 5 uses in-year |
| `meta bullshit` / `reports` | 1 | publication-about-itself cadence |
| Warm repeats | 4 | long-dormant tags with real history |
| **Brand-new tags** | **16** | 53% brand-new rate |

Recompute these from the live sheet every run. The rates drift, and `foom` in
particular has trended up.

### 5. Recency

Days since last use for every repeat tag. A high-count tag with an unusually
long dry spell is the strongest repeat signal available, stronger than raw
frequency. Flag any tag whose current gap exceeds its own historical median.

### 6. Gap analysis

The part that produces surprises. Probe the whole corpus, Topic and Title
together, with a keyword list spanning the lanes the publication plainly cares
about, and collect the ones returning zero. Probe at minimum:

- **Calendar** against the holidays already tagged.
- **AI research and governance** vocabulary, tested against the volume of AI
  fiction already published.
- **The user's profession**, currently parenteral manufacturing and regulatory
  affairs.
- **Hobbies and home**, the reset-valve topics that follow a dense run.
- **Geography**, especially large countries with no tag.
- **Sport, science and environment** against their existing neighbours.

A zero is interesting only in contrast. "No Halloween" matters because ten other
holidays are tagged; "no interpretability" matters because the catalogue holds
eighty foom stories. Report the contrast, not the bare absence.

### 7. The news layer

WebSearch the live cycle, weighted toward the user's Tier 0 feeds: AI policy,
safety and forecasting, progress and economics writing. The outside sources in
`dmf-story-brief`'s `references/intake.md` are fair game here too, under their
rules. A topic with a dated hook inside the window outranks one without.

### 8. The personal layer

Check memory for profession, location, hobbies, travel and the cats before
ranking. These decide several slots outright, and they are the difference
between a forecast for this publication and a forecast for any publication.

### 9. Rank and write

Rank by probability the tag appears at least once in the window. Use bands and
say they are bands: 80%+ near-certain, 50-79% likely, 30-49% even money, 15-29%
live long shot. Nothing below 15% earns a slot.

## Output format

One markdown file, `DMF_Topic_Forecast_<N>_<YYYYMMDD>.md`, beside the tracker.
Sections, in order:

1. **Provenance header.** Tracker row count, newest row date, staged `mtimeMs`,
   generation date, window covered, and any freshness gap.
2. **The window.** Cadence arithmetic and the calendar anchors inside it.
3. **The slot math.** Base-rate table and the allocation table.
4. **The ranked N.** A table: rank, tag, probability, last used, one-sentence
   rationale.
5. **Reading the list.** Which ranks are accounting, which are calendar, which
   are structural gaps, which are reset valves.
6. **Considered and left off.** Near-misses with the reason, so the next run
   does not re-derive them.

Deliver with `SendUserFile`, then `device_commit_files` into the working
folder beside the tracker.

## Score procedure

In `references/score.md`. Run it whenever the tracker has advanced past an
unscored forecast's stamp, and carry its band corrections into the next
forecast. Score mode is the point of the forecast exercise, so offer it
whenever an unscored forecast exists.

## Slate procedure

In `references/slate.md`: the Review, the seven lanes and their methods, the
row format the brief parses, the Discourse method and the Steer paragraph.

## Invariants

- **Read-only on the workbook.** No sheets, no rows, no formula edits, ever.
- **Whole-tag semantics.** Split on semicolons, matching the Summary formulas.
- **Every forecast carries its provenance stamp.** A forecast that cannot be
  dated against a tracker state cannot be scored, which makes it decoration.
- **House tags get counts, not ranks.** Predicting that `foom` will appear is
  not a prediction. The count and the timing are.
- **Half the list will be tags that have never existed.** If the brand-new share
  of the output is far below the corpus's brand-new rate, the forecast has
  collapsed onto the familiar and needs redoing.
- **Never draft the story here.** Hand off to `dmf-story`.
- **A written forecast or slate is never edited.** `dmf-story-brief` records
  spent topics in `DMF_Brief_Ledger.md` and leaves both as written, so Score
  mode reads exactly what Forecast mode produced.
- **`cats` is never a slate row.** The automated route never takes it; it
  stays in Forecast mode as house accounting. `foom` is a slate tag like any
  other and may hold several rows.
- **Every slate carries its provenance**, the ledger's `mtimeMs` beside the
  tracker's.

## Version control and maintenance

This skill is versioned. The current version is **v4.0**, recorded on the first
line of `VERSION` in the root directory; the history is `CHANGELOG.md`, also in
the root. On any modification, bump one whole number and add a `CHANGELOG.md`
entry recording the version, the date, what changed and why. A version bump
without a changelog entry is an incomplete change.

**SKILL.md has a hard ceiling of 250 lines.** Anything past it moves to a
`references/` file, and a reference file is named here only once it exists.
