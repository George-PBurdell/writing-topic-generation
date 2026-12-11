# Slate Mode and the Review

The monthly topic menu for the automated route. `dmf-story-brief` reads the
newest slate every day and picks from it as one of its inputs, beside fresh
sparks and the cast. A slate row is an option for a run to choose, so it
carries a seed and a source instead of a probability. This file is the only
home of the slate's format.

**When:** the monthly scheduled run (after `dmf-story-tracker-update` has
finished), or when the user asks for a slate. A scheduled run that names no
mode runs Slate.

**Output:** `DMF_Topic_Slate_<YYYYMMDD>.md` in the DMF working folder, beside
the tracker. Never edited after it is written.

## Procedure

1. **Stage and gate.** Stage the tracker and record its `mtimeMs`; stage
   `DMF_Brief_Ledger.md` (read-only) and record its `mtimeMs`. Apply the
   freshness gate in SKILL.md. In an unattended run a stale tracker does not
   stop the slate: record the gap in the provenance line and proceed.
2. **The Review** (below), on the ledger rows dated since the last slate.
3. **Size the lanes**: the starting sizes, moved by the Review.
4. **Fill each lane** by its method.
5. **Write the Steer paragraph** from the Review.
6. **Write the file**, deliver it with `SendUserFile`, and commit it to the
   working folder.

## Lanes

Starting sizes; the Review moves them month to month. About 40 rows in all.

| Lane | Rows | What fills it | Method |
| --- | --- | --- | --- |
| Core | 12 | Tags with the strongest blended base rate or the longest dry spell | Forecast steps 3 to 5 in SKILL.md. House tags get as many rows as their blended slot count, each with its own seed: three `foom` rows mean three different `foom` stories |
| Gaps | 6 | Zero-coverage contrasts | Forecast step 6, the gap probe |
| Calendar | 5 | Dated anchors inside the month, each with its date | Forecast step 2's calendar, plus Federal Register comment deadlines and effective dates |
| Discourse | 6 | Themes rising in AI discussion, each citing two or three posts with dates | The Discourse method below |
| Curiosities | 6 | Non-AI wonder: science, engineering, history, odd facts, and the professional lane (recalls, warning letters) | One row per source read, from the Curiosities sources below |
| Revisits | 3 | A catalogue premise with an open end, or a second outing for a character next in line for promotion | The tracker's Notes column; `dmf-story`'s `casting-priority.md`, Promotion |
| Arc seeds | 0 to 2 | A pairing and premise, when no arc is open or one closes this month | `DMF_Continuity.md`; the roster. Only while the continuity file's switch reads `on` |

**`cats` never appears as a slate row.** It stays in Forecast mode as house
accounting for the hand route. `foom` is a slate tag like any other.

## Sources

The routes, windows and rules for every outside source live in
`dmf-story-brief`'s `references/intake.md`. Read that table; this file names
which lane reads which source.

- **Discourse:** LessWrong (35 days), Hacker News, Hugging Face Daily Papers,
  the AI Incident Database, and WebSearch across the Tier 0 AI feeds.
- **Curiosities:** Quanta and Construction Physics, the month's XKCDs and
  SMBCs, APOD, Our World in Data, the Public Domain Review, Atlas Obscura,
  arXiv outside `cs.AI`, USGS, the FDA recalls feed and the Federal Register.

The intake rules bind the slate too: dates first, robots first, paraphrase
only, no fiction as a source, real people offstage, companies in enforcement
notices fictionalized, disasters at a distance.

### The Discourse method

LessWrong's robots.txt disallows `/allPosts` and `/graphiql`, so the monthly
"top" listing is off limits. The agent API routes are enough:

1. Fetch `/api/curated?limit=30` and `/api/home?limit=50`; add
   `/api/latest?limit=100` when the month's last week matters.
2. Keep posts dated in the last 35 days, and sort them locally by karma per day
   since posting, because the routes do not state their order.
3. Count tags across the kept posts. A theme is a tag, or a pair of tags that
   travel together, carried by three posts or by one post above 300 karma.
4. Write each theme as a tag in the publication's own words ("evaluation
   awareness", "score-seeking"), citing two or three posts with dates.
5. Skip Fiction-tagged posts and themes about one named person's conduct.
   Takeoff themes may carry the `foom` tag.

Do the same, lighter, across Hacker News, Hugging Face and the incident
database: one theme each at most, when one stands out.

## The file

```markdown
# DMF Topic Slate, <Month YYYY>

Provenance: tracker <rows> rows, newest <date>, mtimeMs <n>; ledger mtimeMs <n>;
generated <YYYY-MM-DD>; serves runs until the next slate. <Any freshness gap.>

## Variety
<The Review's counts, as a short table, and its flags.>

## Steer
<One paragraph the brief reads as a soft weight.>

## Lanes
<Lane | Rows, as sized this month, with the reason for any change.>

## Slate
| # | Tag | Lane | Seed | Source and date | Use by |
| --- | --- | --- | --- | --- | --- |
| 1 | foom | Core | <one sentence of premise> | Tracker base rate | - |
| 14 | evaluation awareness | Discourse | <premise> | LessWrong, "<title>", 13 Nov 2026; ... | 2026-12-20 |

## Considered and left off
<Near-misses with the reason.>
```

- **`#`** numbers rows from 1 through the slate, unique within it. The brief
  logs `#<n> <tag>` and spends rows by number and tag.
- **Tag** is the keyword as a tracker entry would read it.
- **Seed** is one sentence of premise, written to be collided with: a
  situation, a pressure, a person in it.
- **Source and date** names where the row came from: a tracker statistic, a
  calendar date, or each cited post or item with its date.
- **Use by** is the last date the row makes sense (a calendar anchor's day, a
  discourse theme's freshness), or `-`. A row past its use-by date is
  ineligible.
- No probability bands: the "no false precision" rule governs every seed and
  rationale.

## The Review

The Review reads the ledger's Runs (v6) rows dated since the last slate and
counts:

- lanes used, engines, forms, voice (person and tense);
- cast type: roster share, originals, which characters and how often;
- spark sources, including any source with zero sparks;
- regions and distances (the Place column);
- endings, and the share carrying `/outside`;
- the AI-cluster share of keywords, counting the sources `intake.md` rule 10
  names;
- thesis families from the Family column, and the `proxy` share
  (`dmf-story-brief`'s `ledger.md`, Family). A row with no Family cell is
  classified from its verbatim thesis with the same question, so the first
  Review can report a baseline.

**Flags.** A collapse is flagged when one engine, form or voice passes 40% of
the month's rows; when the roster share falls under 50%; when one region passes
25%; when AI-cluster topics pass 60%; when `proxy` theses pass 25%; when an
original's full name repeats; or when one character appears in more than a
fifth of the month's rows.

**Response, input side.** Move lane sizes in the new slate (Curiosities 6 to 9,
say), and write the Steer paragraph as plain advice the brief's freshness score
leans on ("favor first-person forms this month"; "rest Claude"; "rest
measurement and certification theses; look for kinship and desire"). Nothing
is forbidden.

**The splint.** When the same flag shows two months running, say so at the top
of the Variety section and name the retired gate that matches it, or for
`proxy` the cooldown (`dmf-story-brief`'s `ledger.md`, the splint ladder); the
brief applies it for
one month. A third month makes it a design question for the editor.

**Before the first v6 rows exist**, the Review reports "no v6 rows yet" and
counts the frozen table's Lens, Ending and When columns instead.

The Variety section takes over from the ledger's old Distribution heading.
