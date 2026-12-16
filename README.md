# Agentrail Agent Readiness Action

Run all 139 Apache-2.0 [Agentrail](https://github.com/agentrail-co/agentrail) Agent Readiness checks on every pull request — against `localhost`, a PR preview deployment, or production.

- Contacts only the site you scan (no signup, no telemetry, no Agentrail API key).
- Checks your site, docs, OpenAPI description, and MCP server.
- Posts a Markdown summary to the Job Summary and optionally comments on the pull request (safe on fork PRs).

## Usage

```yaml
name: Agent Readiness

on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  readiness:
    runs-on: ubuntu-latest
    steps:
      - uses: agentrail-co/readiness-action@v1
        with:
          url: https://example.com
          fail-below: 70
          comment: 'true'
```

See the full inputs, outputs, and preview deployment recipes in [`agentrail-co/agentrail`](https://github.com/agentrail-co/agentrail/tree/main/action).

## License

Apache-2.0 — see [LICENSE](./LICENSE).
