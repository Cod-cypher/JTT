# jadetitleservices.com: instructions for Claude

Jekyll site on GitHub Pages. **Every push to `main` goes live** at https://www.jadetitleservices.com within about a minute. There is no staging site: work on a branch and push only when asked. `CLAUDE.md` and `README.md` are excluded from the build in `_config.yml`.

Content rules (what Jade may and may not claim) are in `PLAN.md` section 2, in the project folder one level up. Read them before writing or editing copy.

## Dates

Never invent, estimate or backdate any date on this site. Every published or updated date must be the real date, taken from git history or given by Ali.

- An article's publish date is the day it first went live: the first GitHub Pages build that contained it (`gh api repos/Cod-cypher/JTT/pages/builds`, dates in UTC). The `_posts/YYYY-MM-DD-slug.md` filename carries that date.
- Show "Updated" (front matter `updated`; JSON-LD `dateModified`) only after a genuine edit to an article that is already live, dated the day that edit went live.
- Legal pages (`privacy/`, `terms/`): `updated` is the day the current text went live.
- Sitemap `lastmod` dates come from `python tools/update_lastmod.py`. Run it before every deploy and commit `_data/lastmod.yml` with the change. Never type these dates by hand.
- If a real date cannot be found, stop and ask Ali. Do not guess.

## Before every deploy

1. `python tools/update_lastmod.py`
2. `bundle exec jekyll build`
3. `python tools/audit.py` must report no problems, no launch blockers and no placeholders.
4. Push `main`, then check the build: `gh api repos/Cod-cypher/JTT/pages/builds/latest`.
