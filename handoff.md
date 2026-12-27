# Handoff: GitHub Profile README Redesign

**Repo:** `jnbrnplbr/jnbrnplbr` (special profile repo, so `README.md` renders on github.com/jnbrnplbr)
**Date:** 2026-12-27 (first redesign: 2026-12-09)
**Status:** The first redesign is live and both workflows run on schedule. The second pass below is in the working tree, not committed yet.

---

## Second pass (2026-12-27): more informative, less noise

| Change | Why |
| :-- | :-- |
| Added "Currently building" with `laravel-workflow-pipelines` | The page never described any actual work |
| Tech stack is now a labelled table: main, infra, exploring | 28 unlabelled icons didn't show what is used most |
| Removed Svelte, Postgres, Redis, Node, Vite, Bash, HTML/CSS, Git, GitHub, Actions, Ubuntu, VS Code icons | Implied by the rest, or no public repo shows them |
| Added three hand-picked technical posts, and cut the automatic list from 5 to 3 | The newest posts are mostly personal essays |
| Removed the details, stats, commit-language and productive-time cards, and the heatmap | They repeated each other, showed an email address, and ranked HTML first |
| Removed the typing SVG, view and follower counters, and the @jpebora badge | They repeated `whoami` or the GitHub sidebar |

### README sections (top to bottom)
1. **Header banner** and one row of badges (Medium, X, open to work)
2. **`$ whoami`:** short YAML-style intro
3. **Currently building:** featured project
4. **Tech stack:** labelled table with skillicons.dev icons
5. **Writing:** "Start here" is edited by hand. "Latest posts" is auto-filled between `<!-- BLOG-POST-LIST:START -->` and `<!-- BLOG-POST-LIST:END -->`
6. **Activity:** streak card, languages by repo, and the contribution snake (dark and light)
7. **Quote and footer wave**

---

## Why some services were swapped

Every image URL was tested on 2026-12-09. These were broken and got replaced:

| Old service | Status | Replacement |
| :-- | :-- | :-- |
| `github-readme-streak-stats.herokuapp.com` | Dead (Heroku free tier ended) | `streak-stats.demolab.com` |
| `github-readme-stats.vercel.app` (stats + pins) | 503 | `github-profile-summary-cards.vercel.app` (pins removed) |
| `github-profile-trophy.vercel.app` | 504 | Removed |
| `github-readme-activity-graph.vercel.app` | 402 | `ghchart.rshah.org` heatmap (removed 2026-12-27) |

The old alt text "Gift's LangStat" / "Gift's language" (copied from another template) was removed too.

---

## Content to verify (written from inference)

These details were inferred from public repos and the GitHub bio. Confirm or edit them:

- [ ] `whoami`: role, "automates", and "exploring" lines
- [ ] Tech stack: Nginx, MySQL, Docker and Ansible are listed, but no original public repo shows them
- [x] AI & machine learning: confirmed as an accelerated course taken, not taught. The earlier "teaching" and "workshops" lines were wrong and are gone

---

## How to maintain it

- **Change the theme color:** the streak card uses `2C9AB7`; the banner and badges use `2c5364`. Find and replace both to re-theme.
- **Feature another project:** copy the block under "Currently building": linked name, status, two or three sentences, then the stack in backticks.
- **Add or remove tech icons:** edit the `i=` list in the skillicons.dev URLs and the text label next to it (icon IDs: https://skillicons.dev).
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
docs(profile): make README more informative and less crowded

- Describe laravel-workflow-pipelines as the featured project
- Replace icon rows with a labelled tech stack table
- Add hand-picked technical posts and show the 3 latest
- Drop repeated stat cards, counters, and the typing SVG
```
