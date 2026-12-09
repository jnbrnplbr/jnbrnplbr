# Handoff: GitHub Profile README Redesign

**Repo:** `jnbrnplbr/jnbrnplbr` (special profile repo, so `README.md` renders on github.com/jnbrnplbr)
**Date:** 2026-12-09
**Status:** Changes are in the working tree. Nothing is committed or pushed yet.

---

## What changed

| File | Change |
| :-- | :-- |
| `README.md` | Full redesign (details below) |
| `.github/workflows/snake.yml` | **New.** Generates the contribution snake SVGs daily |
| `.github/workflows/blog-posts.yml` | **New.** Pulls the latest Medium posts into the README every 6 hours |
| `handoff.md` | **New.** This file |

### README sections (top to bottom)
1. **Header banner:** capsule-render wave with "0xB79e" and a tagline
2. **Typing SVG:** rotating one-liners about current focus areas
3. **Badges:** Medium, X, @jpebora, "Open to opportunities", profile views, followers, location
4. **Quote:** kept from the original README
5. **`$ whoami`:** YAML-style intro block
6. **Tech stack:** skillicons.dev, in three rows (Languages / Frameworks / DevOps & Tools)
7. **Featured projects:** markdown table with stack badges (6 repos)
8. **GitHub analytics:** profile-summary-cards (details, stats, commit languages, repos per language, productive time at UTC+8), streak card, and a collapsible contribution heatmap
9. **Latest writing:** auto-filled between `<!-- BLOG-POST-LIST:START -->` and `<!-- BLOG-POST-LIST:END -->`
10. **Snake animation:** `<picture>` element with dark and light variants
11. **Footer wave**

---

## Why some services were swapped

Every image URL was tested on 2026-12-09. These were broken and got replaced:

| Old service | Status | Replacement |
| :-- | :-- | :-- |
| `github-readme-streak-stats.herokuapp.com` | Dead (Heroku free tier ended) | `streak-stats.demolab.com` |
| `github-readme-stats.vercel.app` (stats + pins) | 503 | `github-profile-summary-cards.vercel.app` + projects table |
| `github-profile-trophy.vercel.app` | 504 | Removed |
| `github-readme-activity-graph.vercel.app` | 402 | `ghchart.rshah.org` heatmap |

The old alt text "Gift's LangStat" / "Gift's language" (copied from another template) was removed too.

---

## Required steps after pushing

1. **Allow workflows to write to the repo.** Settings → Actions → General → Workflow permissions → **Read and write permissions** → Save.
2. **Build the snake for the first time.** Actions tab → "Generate contribution snake" → **Run workflow**. This creates the `output` branch. Until it runs, the snake image shows as broken (404).
3. **Load the blog list.** Actions tab → "Latest Medium posts" → **Run workflow**. This fills the Latest Writing section right away instead of waiting up to 6 hours.

---

## Content to verify (written from inference)

These details were guessed from public repo names and the GitHub bio. Confirm or edit them:

- [ ] `whoami` → `currently:` items (workflow pipelines, AI/ML workshops, self-hosting)
- [ ] `whoami` → `role:` "Full-stack developer & tech generalist"
- [ ] Project description for `laravel-workflow-pipelines` ("Composable workflow pipelines for Laravel apps")
- [ ] Tech stack icons: drop any you don't actually use (e.g. `ts`, `postgres`, `redis`)
- [ ] Choice of the 6 featured projects
- [ ] Badge links: `x.com/jnbrnplbr`, `github.com/jpebora`

---

## How to maintain it

- **Change the typing lines:** edit the `lines=` parameter in the typing SVG URL. Separate lines with `;` and URL-encode spaces as `+`.
- **Change the theme color:** the accent `2C9AB7` is used throughout. Find and replace it to re-theme.
- **Add a featured project:** add a row to the projects table. Badges come from `https://img.shields.io/badge/-<Label>-<hex>?logo=<simpleicons-slug>&logoColor=white&style=flat-square`.
- **Add or remove tech icons:** edit the `i=` list in the skillicons.dev URLs (icon IDs: https://skillicons.dev).
- **Change the number of blog posts:** set `max_post_count` in `.github/workflows/blog-posts.yml`.
- **Snake colors:** set the `?palette=` / `?color_snake=` options in `.github/workflows/snake.yml` (see [Platane/snk](https://github.com/Platane/snk)).

---

## Known risks

- **Third-party image services can go down.** They are free, community-hosted Vercel/Heroku-style instances, which is exactly why the old ones broke. If a card stops rendering, test the URL with `curl -I` and swap or remove it.
- **Blog workflow commits to `main`.** Every run with new posts adds a commit (`docs: update latest blog posts`). Pull before you edit locally to avoid conflicts.
- **Scheduled workflows pause automatically** after 60 days without repo activity. Re-enable them from the Actions tab if that happens.

---

## Suggested commit message

```
docs(profile): redesign README and add auto-update workflows

- Add animated header/footer banners, typing SVG, and social/status badges
- Add terminal-style "whoami" intro and grouped tech stack icons
- Replace pinned cards with a featured projects table
- Swap dead stat services (Heroku streak, readme-stats, trophies,
  activity graph) for working alternatives
- Add contribution snake workflow (daily, outputs to `output` branch)
- Add Medium blog post workflow (updates README every 6 hours)
```
