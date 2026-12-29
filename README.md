# CitedWise AI-readiness check

A GEO/AEO (generative and answer engine optimization) audit for CI/CD. This GitHub Action checks whether ChatGPT, Claude, Perplexity, Gemini and Google AI Overviews can reach, read and quote your page, and fails the build when its [CitedWise](https://citedwise.com) score drops below a threshold. A deploy that adds `noindex`, breaks server rendering or blocks most AI search crawlers never reaches production unnoticed.

## Quick start

1. [Create a free CitedWise account](https://citedwise.com/login) and create an API key in **Settings, API & data**.
2. In your repository, **Settings → Secrets and variables → Actions → New repository secret**: name it `CITEDWISE_API_KEY` and paste the key.
3. Add this workflow:

```yaml
# .github/workflows/ai-readiness.yml
name: AI readiness
on:
  push:
    branches: [main]
jobs:
  citedwise:
    runs-on: ubuntu-latest
    steps:
      - uses: citedwise/action@v1
        with:
          url: https://example.com/
          fail-under: 80
          api-key: ${{ secrets.CITEDWISE_API_KEY }}
```

The job fails when the score is under 80. The run summary shows the score, a link to the full report and the top fixes.

The page must be publicly reachable: a production URL or a preview deployment works, `localhost` does not.

## What it checks

31 checks per page, including:

- **AI crawler access:** `robots.txt` rules for 18 AI crawlers, `noindex`, HTTP status and redirects
- **Rendering:** whether your content is in the HTML without JavaScript
- **Discoverability:** `llms.txt`, XML sitemap, canonical URL
- **Structured data:** valid JSON-LD and content schemas
- **Content and trust:** headings, quotable paragraphs, bylines and update dates (on articles)

## How many runs the free key covers

Each run is one audit. A free account gets about 50 audits a month: enough to check one page on every deploy if you deploy about once a day. Gating every pull request, or auditing a whole site, needs a paid plan: see [pricing](https://citedwise.com/pricing).

## Examples

| Workflow | What it does |
|---|---|
| [`examples/single-page.yml`](examples/single-page.yml) | Audits a preview deployment once it is ready and fails under a threshold. |
| [`examples/whole-site.yml`](examples/whole-site.yml) | Audits every page in the sitemap, weekly (Pro and Agency plans). |
| [`examples/fix-pull-request.yml`](examples/fix-pull-request.yml) | Opens, or updates, a pull request with the page's fix pack. |

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `url` | yes | | The page to audit, or the site in `site` mode. Must be publicly reachable. |
| `api-key` | yes | | Your CitedWise API key. Pass it from a secret: `${{ secrets.CITEDWISE_API_KEY }}`. |
| `fail-under` | no | `70` | Fail the job when the score is below this (0–100). `0` reports without failing. |
| `site` | no | `false` | `true` audits the whole site from its sitemap instead of one page (Pro and Agency plans). |
| `fix-pr` | no | `false` | `true` opens or updates a pull request with the fix pack. Single-page mode only. Needs `actions/checkout` first and `contents: write`, `pull-requests: write` permissions. |
| `fix-dir` | no | `citedwise-fixes` | Folder in your repository for the fix pack files. |
| `public-dir` | no | | Your site's static folder, e.g. `public`. When set, the pull request creates `llms.txt` there if it is missing and adds AI search crawler groups to `robots.txt`. Crawlers it already names are left alone. |
| `fix-branch` | no | `citedwise/fixes` | Branch the fix pull request is pushed to. Re-runs update it. |
| `fix-base` | no | default branch | Branch the fix pull request targets. |
| `github-token` | no | `${{ github.token }}` | Token that pushes the fix branch and opens the pull request. |
| `api-url` | no | `https://citedwise.com` | CitedWise API base URL. |
| `version` | no | pinned | Version of the [`citedwise`](https://www.npmjs.com/package/citedwise) CLI the Action runs. Each Action release pins one; override it only to test another. |

## Outputs

| Output | Description |
|---|---|
| `score` | The AI-readiness score, 0–100. |
| `report-url` | Link to the full report. |
| `pull-request-url` | The fix pull request, when `fix-pr` opened or updated one. |

Use them in later steps:

```yaml
      - id: citedwise
        uses: citedwise/action@v1
        with:
          url: https://example.com/
          api-key: ${{ secrets.CITEDWISE_API_KEY }}
          fail-under: 0
      - run: echo "Score ${{ steps.citedwise.outputs.score }}: ${{ steps.citedwise.outputs.report-url }}"
```

## The API key secret

- Create the key in your CitedWise account under **Settings, API & data**. It is shown once; rotating it there revokes the old one.
- Store it as a repository or organisation secret named `CITEDWISE_API_KEY`, and pass it as `api-key: ${{ secrets.CITEDWISE_API_KEY }}`. Never write the key into the workflow file.
- GitHub does not give secrets to workflows triggered by pull requests from forks, so the audit cannot run there. Run it on `push`, `deployment_status`, `schedule` or `workflow_dispatch`, or on pull requests from branches in your own repository.

## Pinning a version

| Reference | What you get |
|---|---|
| `citedwise/action@v1` | The latest `v1.x.y`. Picks up new checks and fixes; inputs and outputs stay compatible. |
| `citedwise/action@v1.2.3` | Exactly that release. Changes only when you change it. |
| `citedwise/action@<full commit SHA>` | Exactly that commit, even if a tag moves. The strictest option, and what many security policies require. Add the version as a comment: `@<sha> # v1.2.3`. |

Each release pins the CLI version it runs, so the same Action version always runs the same audit code. Dependabot can keep pinned versions current:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

## Without GitHub Actions

The Action wraps the [`citedwise`](https://www.npmjs.com/package/citedwise) CLI, which runs in any CI:

```bash
export CITEDWISE_API_KEY=...
npx citedwise https://example.com/ --fail-under 80
```

See the [docs](https://citedwise.com/docs) for the CLI, the REST API and the MCP server.

## FAQ

### How do I fail a CI build if AI crawlers can't read my website?

Add this Action and set `fail-under` (default 70). `noindex`, an error status, a page with almost no content without JavaScript, or a `robots.txt` that blocks most AI search crawlers caps the score at 45, so the job fails at any threshold above that. Blocking only a few search crawlers lowers the score slightly, and the report names them. Blocking training-only crawlers such as GPTBot costs nothing.

### Does it work with GitLab CI, Jenkins or other CI systems?

Yes. Run `npx citedwise <url> --fail-under 80` in any CI with Node.js 20.11 or newer, with `CITEDWISE_API_KEY` set.

### Is there an MCP server?

Yes. CitedWise has a hosted MCP server, so assistants such as Claude, ChatGPT and Cursor can run audits and fetch fixes. See the [docs](https://citedwise.com/docs) for setup.

### Does a high score mean ChatGPT will cite my site?

No. It means the page is in good shape for assistants to reach, read and quote; check the report for any individual crawler you block. Whether they cite it also depends on your content and reputation.

## License

[MIT](LICENSE)
