# AGENTS.md

## Cursor Cloud specific instructions

This workspace is a multi-repo container under `/agent/repos/` with two independent git repositories:

| Repo | Path | Product |
|------|------|---------|
| **html** | `/agent/repos/html` | Static landing page (GitHub Pages) |
| **justtest** | `/agent/repos/justtest` | Empty placeholder (README only) |

There is no root `package.json`, Docker Compose, or shared build tooling. Neither repo defines lint, test, or build scripts.

### html (runnable product)

Serve locally with Python (preferred — no install step):

```bash
cd /agent/repos/html && python3 -m http.server 8080
```

Alternative with Node:

```bash
npx --yes serve /agent/repos/html -p 8080
```

Verify:

- `http://localhost:8080/` — meta page showing escaped HTML source with clickable links inside the `<pre>` block
- `http://localhost:8080/html.html` — rendered “WELCOME, you might be lost.” page with three outbound links

Production hosting is GitHub Pages (see `CNAME` for custom domain `jovylle.us.to`). No local build step is required before deploy.

### justtest

No application code or dev server. Nothing to run until code is added.

### Lint / tests

Not configured in either repository. For `html`, manual browser verification (or HTTP status checks via `curl`) is the practical smoke test.
