# yaleman.github.io

This repo builds a simple static page that lists public GitHub repositories.

## How it works

1. `generate.py` calls the GitHub REST API for a username.
2. It writes `site/index.html` with:
   - active repos first
   - archived repos in a section at the end
3. The page uses static assets in `site/`:
   - `site/style.css`
   - `site/search.js`

The search box filters in real time by:
- repository name
- language
- description

## Run it locally

Generate the page:

```bash
uv run python generate.py --username yaleman --output site/index.html
```

Optional token for higher API limits:

```bash
GITHUB_TOKEN=your_token uv run python generate.py --username yaleman --output site/index.html
```

## Checks

Run all checks:

```bash
just check
```

Run tests:

```bash
just test
```

## Publishing

GitHub Actions workflow: `.github/workflows/publish-site.yml`

It:
- runs daily at 06:00 AEST (UTC+10)
- can also run manually
- generates the page first
- only deploys if generation succeeds
- records a successful publish at most once every 30 days on the dedicated
  `publish-heartbeat` branch, using the workflow's built-in token

The heartbeat is separate from the Pages deployment and never pushes to the
protected `main` branch. This replaces the previous attempt to commit the
rendered index to `main`, which was rejected by required PR checks. The Pages
artifact remains the published site. A failed heartbeat push fails the job
rather than masquerading as a no-change result. GitHub's 60-day inactivity
policy describes repository activity; verify the heartbeat results and the
schedule's active state after deployment.
