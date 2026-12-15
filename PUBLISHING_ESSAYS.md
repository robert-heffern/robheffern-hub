# Publishing Syntopicon essays to the site

How a finished essay in the writing folder becomes a live page at
`robheffern.palaich.net/essays/`. No build script is needed — it's a file copy
plus a few lines of JSON.

## The two places files live

- **Source (where you write):** `~/rob/syntop Essays/essays/`
  Files are named `Category_Idea_slug.md` (e.g. `Justice_6c_not-yours-to-give-away.md`)
  and are **raw**: a `# Title` line, then the body. No frontmatter.
  (`_scratch.md` and `_v2`/old copies are working files — ignore them.)

- **Site (this repo):** `robheffern-hub/src/content/essays/<slug>.md`
  Same body, but with YAML frontmatter on top and the `# Title` line removed.
  Astro turns each file here into `/essays/<slug>/` automatically.

## What a site essay file looks like

```
---
title: "Bad Soil"
category: "Knowledge"
idea: "10"
subidea: "Knowledge 10"
excerpt: "The greatest library in the world sat a thousand years in peaceful hands that could read every word, and produced almost nothing new. Why."
---

For a thousand years, the richest library in the world sat in a city at peace...
```

Field rules:

- **title** — the text from the source `# Title` line.
- **slug** (the filename here, and the URL) — the **title**, lowercased and
  hyphenated. Use the title, *not* the source filename's tail, which is
  sometimes a stale working name. (Example: the file
  `Relation_creatures-and-god_partly-real.md` was retitled "The Star That Owes
  You Nothing," so its slug is `the-star-that-owes-you-nothing`.)
- **category** — the Great Idea name (`Knowledge`, `Justice`, `Sign and Symbol`…).
- **idea** — the subtopic code from the filename, keeping any letter/parens
  exactly: `6c`, `3a`, `1g(3)`, `4d(3)`, or just `10` when there's no letter.
- **subidea** — `"<category> <idea>"`, e.g. `"Justice 6c"`, `"Knowledge 10"`.
  **This string must exactly match a key in `src/data/syntopicon.json`**
  (see below) or the "Where this connects" block won't render.
- **excerpt** — a 1–2 sentence hook, 8th-grade level, that names the wrong
  belief the essay overturns. Written by hand, not pulled from the text.
- **body** — the source file with the first `# Title` line (and the blank line
  after it) removed. Nothing else changes.

## The connections ("Where this connects")

The cross-links at the bottom of each essay come from
`src/data/syntopicon.json`, **not** from a live read of `lookupSubtopics.xlsx`.
That json was built once from the full xlsx and already contains, for **all
~2300 subtopics**:

- `idea_slug` — category → URL slug for its idea page
- `subidea_blurb` — subtopic → one-line description
- `subidea_out` — subtopic → the list of great ideas it connects to
- `backlinks` — reverse of the above

**You do not need the xlsx to publish.** Those three maps are already complete.
When you add an essay you only touch the three per-essay maps:

1. `essays["<slug>"]` — add an object:
   `{"slug","title","category","idea","subidea","excerpt"}` (same values as the
   frontmatter).
2. `essays_by_idea["<category>"]` — append `"<slug>"` (create the key if the
   category has no essays yet).
3. `essays_by_sub["<subidea>"]` — append `"<slug>"` (create the key if needed).

Step 2 is also what makes the new essay **light up (✦) as a live link** on the
*other* essays that already point to its category — so it's not optional.

Sanity check before you commit: the essay's `subidea` string should return a
non-empty list from `subidea_out`, and its `category` should exist in
`idea_slug`. If `subidea_out["<subidea>"]` is missing, the subtopic label is
wrong — fix the `idea`/`subidea` to match the Syntopicon code exactly.

## Deploy

Everything is static. Once the 7-or-so files are in place:

1. Open **GitHub Desktop** — you'll see the new `src/content/essays/*.md` files
   and the changed `src/data/syntopicon.json`.
2. Commit and push.
3. Cloudflare Pages rebuilds automatically; pages go live at
   `robheffern.palaich.net/essays/` in a couple of minutes.

After deploy, click one new essay and confirm the "Where this connects" and
"More under <category>" blocks render — that's the only part that depends on
the json being right.
