# Steel Thread — Deployable Agent Diagnostic

A single-file, self-contained diagnostic that scores how deployable an AI agent is
across four pillars (Agency, Presence, Learning, Evaluation & Ops) and returns a band,
a radar chart, and per-pillar reading from [The Steel Thread](https://leonardoborges.substack.com).

Hosted at **https://diagnostic.steelthread.cc** via GitHub Pages.

- `index.html` — the entire tool. No build, no dependencies, no external requests
  (all CSS/JS inline, logo embedded as data URIs). Just open it.
- `CNAME` — the custom domain GitHub Pages serves it under.

The canonical source lives in the private newsletter vault at
`other-projects/deployable-agent/diagnostic-v0.html`. This repo is the **publish target
only** — edit there, then copy the file here as `index.html` to release.

## Deploy

### 1. Push this repo to GitHub (public)

```sh
gh repo create theleoborges/steelthread-diagnostic --public --source=. --remote=origin --push
```

Public is required for free GitHub Pages. This repo holds only the built tool, so there's
nothing private to leak (unlike serving Pages straight from the vault).

### 2. Turn on Pages

Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `/ (root)` → Save.
The `CNAME` file is already committed, so the custom domain populates automatically.

### 3. DNS — one record

Wherever `steelthread.cc` DNS lives, add:

```
CNAME   diagnostic   theleoborges.github.io
```

The apex (`steelthread.cc → substack`) is a separate rule and is untouched — subdomains
don't inherit the apex redirect.

**On Cloudflare:** set this record to **DNS-only (grey cloud)**, not proxied. Proxied +
GitHub Pages causes redirect loops and cert issues; let GitHub terminate TLS.

### 4. HTTPS

Back in **Settings → Pages**, once DNS resolves (minutes to an hour), tick
**Enforce HTTPS**. GitHub provisions a Let's Encrypt cert automatically.

## Updating the tool

1. Edit the source in the vault (`diagnostic-v0.html`).
2. Copy it over: `cp …/diagnostic-v0.html index.html`
3. `git commit -am "…" && git push` — Pages redeploys on push.

Bump `SCHEMA_VERSION` in the HTML whenever question text or columns change, so logged
rows stay interpretable across versions.
