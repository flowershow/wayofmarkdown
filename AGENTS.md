# AGENTS.md — instructions for AI agents working on this repo

This repo is **The Way of Markdown** (https://wayofmarkdown.com): a content site teaching the markdown-based way of working, published with Flowershow. The markdown in this repo *is* the site. Owner: Rufus Pollock (@rufuspollock).

## Orient yourself (read in this order)

1. `docs/vision.md` — what this project actually is (core insight: nobody cares about markdown per se; the ecosystem and use cases are the point; Flowershow stays secondary)
2. `docs/plans/` — current version plan (with work log), content map, marketing plan
3. GitHub issues — the canonical task tracker (see Workflow below)

## Workflow

- **Tracking lives in GitHub issues**: a version epic (currently #67, v0.2) links sub-issues per big item; loose ideas go to the inbox issue (#45). Close sub-issues with a "what happened" writeup — they double as the project's history.
- **Make the call yourself** on reversible design, IA and content choices: decide, ship, and log the reasoning in #57. Don't ask Rufus to pick between options, and don't just execute his musings literally; he wants judgment.
- **Act first, review later.** Rufus delegates fully: proceed without asking for anything reversible, and append a short comment per work session to the review log issue (#57) listing judgment calls, prose worth a skim, and unverified fact-claims. Ask first only for irreversible or outward-facing steps (deleting things you can't restore, posting/emailing as Rufus, anything touching other repos or services).
- **Commit and push to `main`** in logical chunks with prefixed messages (`content:`, `docs:`, `voice:`, `seo:`, `launch:`). Pushing deploys the site (usually live within ~1–2 minutes). After significant pushes, spot-check live URLs.
- Also update the narrative log in the current `docs/plans/v*.md` when a session changes project state, Write a handoff (`docs/handoff/next-<date>.md`: state, next steps, open items) only at special points, such as a direction change or a long pause, not every session. **Keep agent context in this repo, not in per-tool memory**: Rufus wants it available to every agent and tool.

## Voice — this is the crucial one

Published prose must sound like Rufus, not like AI. This is a hard requirement (issue #58).

1. **Load the `write-like-me` skill** (`.claude/skills/write-like-me/`) before drafting or editing any published page. Its voice profile (`references/voice-profile.md`) defines the voice; its rules ban the AI register (negation flips, snappy triads, "delve", inspirational wrap-ups, em-dash tics).
2. **Run `python3 scripts/voice-lint.py`** before committing prose. It must pass (suppress genuine false positives inline with `<!-- voice-lint-ok: reason -->`). The lint is the floor, not the voice: after it passes, read a paragraph aloud — if it sounds like a keynote, rewrite it.
3. **When Rufus has a draft, start from it and edit lightly.** Never rewrite his text into polished-AI register; keep his phrasings, jokes and asides. His originals: `docs/manifesto/draft-2026-01.md`, `markdown-database.md`, rufuspollock.com.

## Outreach

Outreach material (launch and campaign plans, HN/Reddit/social posts, outreach emails, dev.to pieces) lives in the [`flowershow/marketing`](https://github.com/flowershow/marketing) repo, tagged `site: wayofmarkdown`. Content and SEO strategy (`docs/plans/marketing.md`, `docs/plans/content-map.md`) stays here.

## Content conventions

- **Structure**: mostly-flat top level with SEO slugs. Guides: `markdown-<x>.md` (index: `markdown-based.md`). Per-app articles: `markdown-in-<x>.md` (hub: `everywhere.md`). Tutorials and howtos: `learn/`. Notes/tools/workflows: `kb/`. Philosophy: `why.md`, `manifesto.md`.
- **Every published page** gets frontmatter `title` and `description` (descriptive and query-matching — the brand name carries no SEO weight, the page titles do).
- **Spoke articles** lead with the answer (syntax table up top), cover quirks honestly, and end with one link deeper into the site. Hub and spokes must link both ways.
- **Guides** follow: what is X → the markdown-based pattern → tools (Flowershow appears as *a* publishing option, never the headline) → walkthrough. Be honest about limits; it's a signature of the voice and the site.
- **Videos**: put the bare YouTube URL on its own line; Flowershow embeds it with the right aspect ratio. Do not hand-write `<iframe>`s (fixed 560x315 gives odd ratios). Index: `videos.md`.
- **New page slugs are permanent** — they become URLs. Think before naming; renames need redirects.

## Publishing mechanics

- Flowershow publishes everything except: paths in `contentExclude` in `config.json` (currently `.claude/`, `docs/`, `scripts/`, README/AGENTS/CLAUDE) and pages with `publish: false` frontmatter. **Anything else you create will appear on the public site** — internal material goes in `docs/`.
- `config.json` must stay valid JSON (`python3 -c "import json; json.load(open('config.json'))"`).
- `llms.txt` exists for AI answer engines — extend it when major pages are added.
- Everything in `assets/brand/` is rendered from `hero-mark.html`, never drawn by hand. To change the mark, change that file and re-render — the recipe is in `docs/plans/2026-08-02-markdown-tai-chi-design.md`.
- Raw `.html` files at the repo root are published verbatim, with no Flowershow chrome, at their `.html` URL only (`/playground.html` works, `/playground` 404s). List them in `contentHide` to keep them out of the sitemap and generated listings. `contentHide` is not privacy: anything unfinished also needs `<meta name="robots" content="noindex">`, because URLs get found whether or not they are in the sitemap.

## Checks before ending a work session

```bash
python3 scripts/voice-lint.py    # voice/anti-pattern lint — must pass
python3 scripts/link-check.py    # wikilinks + relative links — must pass
```

Plus: valid config.json if touched, and live-URL spot-checks after deploy.

## Repo map

```
index.md, why.md, manifesto.md      site core
basics.md, everywhere.md            syntax primer; markdown-in-X hub
markdown-based.md, markdown-*.md    guides section
markdown-in-*.md                    per-app articles
learn/                              tutorials, howtos, onboarding path
kb/                                 knowledge-base notes
videos.md, llms.txt                 media index; AI-engine manifest
playground.html, tai-chi*.html      raw HTML pages, published but in contentHide
hero-mark.html                      animated brand mark; source of every asset in assets/brand/
press.md, assets/brand/             public press kit and its rendered logo/GIF/PNG assets
docs/                               internal: vision, naming, plans, manifesto sources (NOT published)
scripts/                            voice-lint.py, link-check.py, check-tai-chi.mjs
.claude/skills/write-like-me/       voice skill + profile
```

`CLAUDE.md` is a symlink to this file so Claude Code loads it automatically; keep the two as one.

## Beads

This repo uses Beads (prefix `wom`) with an embedded Dolt database, alongside GitHub issues (see Workflow above). In each clone, configure Git hooks with `git config core.hooksPath .beads/hooks`. At session start, run `git pull`, `bd dolt pull`, and `bd status`. At session end, commit work and run `git push`; the repo-local pre-push hook also pushes Beads Dolt data. If that hook reports a sync failure, run `bd dolt push` manually. JSONL export is for interchange and viewers; Dolt remotes provide cross-machine sync.

Keep beads short: a title, a line or two, and a pointer. Long briefs, specs and notes go in `docs/plans/` (or the relevant `docs/` file) and the bead links to them.

## Changelog

At session end, only log new features or significant reader-facing changes
(behaviour, fixes to materially broken functionality, or public content).
Skip polish, tidying, and small fixes as standalone entries; include them only
as supporting detail in a larger feature or release announcement that qualifies
on its own. Planning/research/design must itself be a significant public
deliverable. When unsure, skip.

Use `changelog/YYYY-MM-DD-slug.md` with `date`/`title`/`promote` frontmatter:
a plain-text title, one or two reader-facing sentences, a live link where
available, and consider a screenshot for visual work. Substantial announcements
can use paragraphs or bullets. Omit internal implementation detail. For the
first entry or when the format is unclear, fetch and follow
https://raw.githubusercontent.com/life-itself/changelog/main/CONVENTION.md

`changelog/` is published at `/changelog` and promoted in the navbar; it is also the site's news stream (the old blog was merged into it on 2026-10-03, `/blog` redirects). Short entries for most changes; a longer story when one deserves it. Entries are public pages, so write them for readers.
