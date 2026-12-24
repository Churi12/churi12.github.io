# CLAUDE.md — churi12.github.io

Personal technical blog for Miguel Santos (GitHub: **Churi12**. Static Jekyll site hosted on GitHub Pages.
Live at **https://churi12.github.io**.

## What this is

- **Jekyll, no theme.** All layouts are hand-written in `_layouts/`; all styling
  is one hand-written file, `assets/style.css`. Do NOT add a theme gem (minima
  etc.) — a theme was tried and removed because it fought the custom CSS.
- **Built by a GitHub Actions workflow** (`.github/workflows/jekyll.yml`), not the
  legacy Pages builder. Pages `build_type` is set to `workflow`. This matters:
  the legacy builder did not apply custom layouts/CSS correctly.
- **Design direction: "the terminal as editorial."** Dark, layered-ink palette
  (base `#0e1217`, never pure black), off-white text, one muted teal signal
  (`#19bd95` / links `#38d2ad`) used ONLY for prompts, status dots, tags, links.
  Type is IBM Plex Sans (display/body) + IBM Plex Mono (structure/code). The
  signature elements are the `$ whoami` shell-prompt hero and the `kubectl`-style
  status-line post metadata (green dot · ISO date · tag). Favicon is a vector
  `>_` prompt in `assets/favicon.svg`. Avoid the AI-cliché "pure-black + neon-green
  hacker" look — the restraint is the point.

## Layout / file map

- `_config.yml` — site config. NOTE: no `email:` field (it renders publicly).
- `_layouts/default.html` — HTML shell: fonts, favicon, sticky nav, footer.
- `_layouts/home.html` — hero + post feed (cards). Hero copy comes from the
  `heading:` front matter in `index.md`, NOT the site title (avoid repeating the
  name; it already appears in nav + footer).
- `_layouts/post.html` — article: back link, title, status-line byline, body.
- `_layouts/page.html` — simple pages (About).
- `assets/style.css` — the entire stylesheet. Starts with empty `---` front
  matter so Jekyll processes it.
- `_posts/YYYY-MM-DD-slug.md` — posts.

## How to add a post

Create `_posts/YYYY-MM-DD-some-slug.md`:

```
---
layout: post
title: "Sentence-case title with a real hook"
date: 2026-06-18
author: Miguel Santos
tags: [loki]          # first tag shows as the status-line chip; use the tool name
---

Body in Markdown.
```

Commit, push to `main`, the Actions workflow builds and deploys in ~1 minute.

## House rules (learned the hard way)

- **Verify live, cache-busted.** GitHub Pages CDN caches ~600s and the browser on
  top of that. After deploying, append `?cb=<something>` to URLs when checking, or
  the user will see a stale version and think it is broken. Most "it's broken"
  reports in this project were stale cache, not real bugs.
- **Screenshot before pushing.** Ruby here is too old for local Jekyll, but Chrome
  is at `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. Render a
  static preview (inline the CSS, mirror the layout HTML) and `--screenshot` it,
  then look at it. A picture catches what greps miss.
- **Liquid runs BEFORE markdown, including inside code fences.** A post that quotes
  a Helm/Go template, or anything else containing `{{ ... }}` or `{% ... %}`, MUST
  wrap the fence in `{% raw %}` / `{% endraw %}`. Without it Jekyll interpolates the
  braces and **silently eats the code block and whatever follows it** — on
  2026-09-16 an unescaped `{{ tpl (mergeOverwrite ...) }}` swallowed its own block
  and the `## The brackets` heading after it. It builds green and deploys, so the
  only way to catch it is to count headings/code blocks on the LIVE page. A local
  markdown-only preview cannot see this class of bug, because the preview does not
  run Liquid.
- **Voice:** first-person, plain, specific, no filler or corporate tone. Every
  post ties back to something concrete (usually an upstream contribution Miguel
  made: "I hit this, read the source, fixed it, here's what I learned"). Sentence
  case everywhere. No em-dashes-as-decoration, no hype.
- **Identity is LOCAL to this repo only.** `git config --local user.name churi12`
  / `user.email miguel_cristinha@hotmail.com`. NEVER touch global git config — it
  holds the work (Kuehne+Nagel) email and must stay untouched.
- **Pushing:** the GitHub token in the macOS keychain (host github.com) is
  Churi12's, with `repo` scope. Pull it with `git credential fill`, never print it.
- **No JS frameworks, no external build step, vanilla CSS only.** Must stay a
  plain static site GitHub Pages can build.

## Existing posts (each maps to a real upstream PR)

- `2026-06-17` Loki retention vs object-store lifecycle policies → grafana/loki#22437
- `2026-06-18` Karpenter provisions, kube-scheduler binds → aws/karpenter-provider-aws#9264
- `2026-06-18` Running loki-canary to catch silent log loss → grafana/loki#22438
- `2026-06-18` Integration-testing the Mimir compactor → grafana/mimir#15709
- `2026-06-18` A timestamp was busting my Go build cache in Alloy → grafana/alloy#6541
- `2026-06-18` Zone-aware Mimir pointed its ingress at a missing service → grafana/mimir#15740
- `2026-06-23` ExternalDNS created the AAAA record, then forgot it existed → kubernetes-sigs/external-dns#6517
- `2026-06-27` A secret got printed as a Go struct into my scrape target → grafana/alloy#6605 (merged)
- `2026-06-27` Argo CD could not lock the ref, so it gave up → argoproj/argo-cd#28469
- `2026-06-28` Istio built the validation context, then refused to authorize it → istio/istio#60720
- `2026-06-28` The CNI pod was waiting for a file only it could write → istio/istio#60721
- `2026-06-28` A CIDR and a list of /32s should be the same thing → istio/istio#60722 (merged)
- `2026-06-29` The label that wrapped → grafana/grafana-tempo-datasource#205
- `2026-07-26` Argo CD resolved my Helm chart as a git repo → argoproj/argo-cd#28904
- `2026-07-26` The cache was right there, just not reachable → argoproj/argo-cd#28905
  (**CLOSED unmerged** 2026-08-24 in favor of #28815, opened six days earlier by another
  contributor. Post stays up, unbadged, with a postscript explaining the miss. Do NOT badge it.)
- `2026-07-26` Letting pyroscope.write decide what to do with a 429 → grafana/alloy#6763
- `2026-07-29` The log level that only looked configurable → stackabletech/airflow-operator#829
- `2026-07-30` Two green PRs, one broken master → argoproj/argo-cd#28979 (+ #28984 follow-up, both merged)
- `2026-09-16` The autocomplete answer that arrived too late → grafana/grafana-tempo-datasource#259
- `2026-09-16` The rack-aware client that never sent its rack → grafana/mimir#16605
- `2026-09-16` The IPv6 address I was told to bracket → grafana/mimir#16606
- `2026-09-30` The store that remembered my Secret forever → grafana/alloy#7273 (merged 2026-10-28)
- `2026-10-21` The actions menu that needed a status first → argoproj/argo-cd#30331
- `2026-10-21` The API host that was never read → external-secrets/external-secrets#7160
- `2026-12-20` The webhook secret that only changed on restart → argoproj/argo-cd#31859
- `2026-12-21` The trace lookup that asked for the wrong name → kiali/kiali#10741
- `2026-12-21` The dry-run that picked a random instance type → aws/karpenter-provider-aws#10084
- `2026-12-22` The scaling rules that only knew one name → grafana/mimir#17850
- `2026-12-22` The stale marker that looked like lost data → grafana/mimir#17851
- `2026-12-24` The denied size that stopped every NodePool → aws/karpenter-provider-aws#10109 (follow up of #10084, which is closed; that post has a postscript)

## Tool icons (added 2026-06-18)

Each post shows a small tool mark keyed on its first tag, via `_includes/tool-icon.html`
(rendered in `home.html` feed cards, left of the title, and in `post.html` header as a
labeled badge). The marks are ORIGINAL minimal geometry in the site's teal/mono language
(loki = stacked log lines, mimir = concentric rings, karpenter = scaling chevrons,
alloy = fused diamonds, external-dns = two linked nodes / a record resolving to an
address, argo-cd = octagon ring with sync arrow, istio = three nodes wired through a
center / the sidecar mesh, tempo = a trace waterfall / staggered spans on a
timeline, airflow = a DAG fanning out into two downstream tasks, external-secrets = a key, kiali = a magnifier over two linked nodes), NOT the upstream brand logos — keeps the palette and avoids
trademark issues. Unknown tags fall back to a generic `>_` prompt glyph. To add a tool,
add a `when` arm to the include and (optionally) note it here. SVGs use `currentColor`;
styling is in the "Tool icons" block of `assets/style.css`.

## Merged badge (added 2026-06-29)

When a post's upstream PR lands, set `pr_status: merged` in its front matter. Both
layouts then render `_includes/merged-badge.html` inline after the title (feed card in
`home.html`, article `<h1>` in `post.html`) — an original git-merge glyph (side branch
curving into the trunk) plus the lowercase word `merged`, as a small teal pill. Styling
is the "Merged badge" block in `assets/style.css`. No badge shows without the front
matter flag, so open PRs stay clean. To mark a newly merged PR: add the one front-matter
line and (separately) append ", now merged." to that post's closing PR sentence. As of
2026-12-22 twenty-one posts carry it, covering twenty-two landed PRs: alloy #6541, loki #22437,
loki #22438, argo-cd #28469, external-dns #6517, tempo-datasource #205, alloy #6763,
alloy #6605, argo-cd #28904, istio #60720, istio #60721, istio #60722,
airflow-operator #829, tempo-datasource #259, mimir #16606, alloy #7273, mimir #16605, argo-cd #30331, mimir #15709, kiali #10741, and argo-cd
#28979 + #28984 (which share the merge-order-race post, so posts and merged PRs are no
longer 1:1).

The remaining unbadged posts are mimir #15740, karpenter #9264,
external-secrets #7160, argo-cd #31859, karpenter #10084 (closed, replaced by #10109), karpenter #10109, mimir #17850,
mimir #17851 (all still open upstream) and
argo-cd #28905 (closed unmerged — never badge that one).

## Post images (added 2026-11-28)

Every post has a real image: a screenshot of the key diff of its upstream PR, taken
from the GitHub files view in dark mode. Front matter carries `diff_image:` (the webp
shown on the page), `image:` (a JPG copy used only as og:image, because LinkedIn does
not take WebP), `pr_repo:` and `pr_number:`. The feed shows the diff under the excerpt,
the article shows it above the body with a `$ git show repo#n` caption.
Files are `assets/img/<post-slug>.webp`, 1600x880 (800x440 at 2x), and
`assets/og/<post-slug>.jpg` made with `sips -s format jpeg -s formatOptions 82 -Z 1200`.

To make one for a new post, use the chrome-devtools MCP: emulate dark and
`800x440x2`, open `https://github.com/<repo>/pull/<n>/files`, run
`../archive/scripts/pr_diff_crop.js` with evaluate_script, then take_screenshot as
webp to the path above. The script picks the first non-test file and the 15 lines
with the most changes; set `window.__prefer = 'pkg/'` via initScript to force a
directory. A generated or decorative cover was tried on 2026-11-28 and rejected as AI
slop; keep images real.

Since 2026-12 GitHub serves new PRs in the `/changes` view, which has no `table.diff-table`,
so the crop script returns `no loaded diff`. Then render the real diff instead: the 15
most-changed lines of the main file from `git diff`, as GitHub-dark HTML, screenshotted at
800x440x2 with the chrome-devtools MCP as webp (macOS `sips` cannot write webp and fails
silently, leaving the old file). The script is a function: run it with format function.

## Personality pages (added 2026-11-28)

- **PR outcome line.** Each post has `pr_outcome:` front matter, shown under the
  image caption as a `# ...` comment line. It comes from the public GitHub API via
  `../archive/scripts/pr_outcomes.py` (writes /tmp/pr_outcomes.json, no token) and is
  then written into front matter by hand or script. Static on purpose: when a PR
  merges, update both `pr_status: merged` and `pr_outcome:`. Approvers exclude bots.
- **Tool filter.** `_includes/tool-filter.html` lists every first tag with a count
  (home and tool pages). Each tool has `tools/<tool>.md` (layout `tool`, permalink
  `/tools/<tool>/`). A new tool needs a new file there. Feed cards are one big link,
  so the tag chip is only a link on post pages.
- **Things I got wrong** is `mistakes.md` at `/mistakes/`, in the nav. Add to it when
  something goes wrong upstream; each item ends with a bold **Now:** line.
- **404.html** is a terminal `cd` error; a tiny inline script fills in the path.
- **About** uses the GitHub avatar as a placeholder until a real photo is chosen.
- `CLAUDE.md` is in `_config.yml` exclude. Before 2026-11-28 it was served at
  /CLAUDE.md on the live site.

## Review fixes (added 2026-11-28)

- `--muted` is `#7d8a97` so meta text passes 4.5:1 on bg and panel. Do not darken it.
- Inline `code` may wrap (`overflow-wrap: anywhere`) and tables scroll inside their own
  box, so no post scrolls sideways at 390px. Check new posts for that on mobile.
- Code blocks have quiet rouge colours (the "Syntax colours" block in the CSS).
- Posts end with other posts of the same tool and older/newer links. Headings get a
  `#` anchor from a small inline script in `post.html`. Reading time is words / 220.
- `jekyll-sitemap` is in the Gemfile and `_config.yml`, `robots.txt` points at it, and
  the feed keeps 100 posts. `Gemfile.lock` is gitignored, CI resolves gems fresh.
- Local build: `docker run --rm -v "$PWD":/srv/jekyll -w /srv/jekyll ruby:3.3 bash -c
  "bundle install >/dev/null; bundle exec jekyll build -d /tmp/o; cp -r /tmp/o _preview"`.
  `_preview` is excluded from the build and must never be committed.
