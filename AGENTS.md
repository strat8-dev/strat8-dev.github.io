# AGENTS.md

Hugo site for strat8.dev, deployed to GitHub Pages by `.github/workflows/deploy.yml` (push to `main` → Hugo latest, extended → Pages). That is the only CI; there is no lint, test, or pre-commit gate.

## Commands

- Dev server: `hugo server` → http://localhost:1313
- Build (same as CI): `hugo --gc --minify`
- Verify AEO after building: `python3 themes/aeo-hugo/scripts/check_aeo.py public` (plain Python 3). Baseline on main: 3 complaints, all "breadcrumb before the last has no item" on the workbench pages. More than that means you broke something.
- Locally installed Hugo is non-extended and works fine: theme CSS is plain, no Sass needed. Themes require ≥ 0.158.

## AEO wiring (all of this fails silently — the build stays green)

- `theme = ["aeo-hugo", "terminal-mono"]`: `aeo-hugo` is the **only** theme that ships the AEO layouts (robots.txt, sitemap.xml, llms.txt, llms-full.txt, per-page markdown twins) — removing it from the list stops them publishing. Theme *order* does not affect output (verified with Hugo 0.174: swapped order builds byte-identically; there are no competing layouts and aeo partials are `aeo-*`-prefixed).
- The `[outputs]` block in `hugo.toml` (`home = ["HTML", "RSS", "LLMS", "LLMSFULL"]`, `page = ["HTML", "MARKDOWN"]`) is what makes Hugo publish those formats. Hugo does not merge a component's `[outputs]`, so it cannot be moved into a theme or "cleaned up"; without it aeo-hugo only prints a warning and the llms.txt/twin files vanish. Keep `HTML` first (the primary output sets permalinks).
- `enableRobotsTXT = true` at the config root is required for robots.txt to exist at all.
- `params.aeo.allowIndexing = true` opts out of aeo-hugo's preview gate, so local (`hugo server`) builds are crawler-visible too, not just production deploys.
- Both themes are **vendored copies** committed into `themes/` (no submodules, despite `submodules: recursive` in the deploy workflow). Edit them in place like regular files; never run `git submodule` against them.

## Content model

- Homepage sections (hero, workbench, contact) are **data in `hugo.toml`** under `[languages.en.params.*]`, not content pages. The workbench is the one section for everything we put out — systems, demos, whitepapers, research notes, anything. Adding a workbench item = an item in `params.workbench.items` (fields: `slug`, `kind`, optional `year`, `title`, `tagline`, `content`, optional `image`, `badges`, `links`, `url`) + a page `content/workbench/<slug>.md` + an image `static/images/workbench/<slug>.svg` only when the item has one.
- `[[menu.main]]` order = nav order = home-page section render order. Every entry except blog is an in-page anchor (`#workbench`, `#contact`); blog links to the real `/blogs/` section.
- Front matter is TOML (`+++`); fields in use: `title`, `date`, `draft`, `image`, `badges`. New files default to `draft = true` (`archetypes/default.md`) — flip it or the page won't publish.
- `content/workbench/_index.md` sets `build.list = "never"` and `build.render = "never"` deliberately: `/workbench/` does not exist on purpose — the homepage is the listing. Do not add a workbench list page.
- The blog (`content/blogs/`, pagerSize 5) is the only section with a list page.
- The site's own `layouts/` directory is empty on purpose — every layout comes from the two themes.

## Repo quirks

- `public/` is gitignored; `resources/_gen/` (Hugo cache) is untracked but **not** gitignored — leave it alone.
- `.hugo_build.lock` is tracked in git — leave it.
- Commit subject convention: `[verb] description` (e.g. `[add] …`, `[update] …`, `[test] …`).
