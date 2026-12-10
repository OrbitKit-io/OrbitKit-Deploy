# OrbitKit Deploy

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/OrbitKit-io/OrbitKit-Deploy?color=blue)](https://github.com/OrbitKit-io/OrbitKit-Deploy/releases)

A GitHub Action that deploys your [OrbitKit](https://orbitkit.io) app site straight from your CI/CD pipeline: the privacy policy, support and account deletion pages, the AASA file for iOS Universal Links, assetlinks.json for Android App Links, and the rest of what your App Store and Google Play listings link to.

Full documentation: [orbitkit.io/api/github-action](https://orbitkit.io/api/github-action/).

## Usage

```yaml
- uses: OrbitKit-io/OrbitKit-Deploy@v1
  with:
    api-key: ${{ secrets.ORBITKIT_API_KEY }}
    app-id: ${{ vars.ORBITKIT_APP_ID }}
```

## Setup

1. **Get your API key** on the [Account page](https://orbitkit.io/account/) → API Keys (type a name, click Create Key). Creating a key requires a card saved as your payment method (Payment Method → Add Payment Method on the same page; saving a card doesn't charge it). Deploying also needs an active subscription, and publishing an app that isn't live yet needs a free slot under your tier's limit of published sites.
2. **Add it as a GitHub secret** in your repo: Settings → Secrets and variables → Actions → Secrets → New repository secret → `ORBITKIT_API_KEY`
3. **Add your app ID** as a variable: Settings → Secrets and variables → Actions → Variables → `ORBITKIT_APP_ID`

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `api-key` | Yes | OrbitKit API key (`ok_xxxx`). Store as a [GitHub secret](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions). |
| `app-id` | Yes | Your OrbitKit app ID |
| `api-endpoint` | No | API base URL (default: `https://api.orbitkit.io`) |

## Outputs

| Output | Description |
|--------|-------------|
| `site-url` | The deployed site URL (e.g., `https://sites.orbitkit.io/my-app/`) |
| `deployed-at` | Deploy timestamp (Unix epoch milliseconds) |

## Examples

### Deploy on push to main

```yaml
name: Deploy Privacy Policy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: OrbitKit-io/OrbitKit-Deploy@v1
        with:
          api-key: ${{ secrets.ORBITKIT_API_KEY }}
          app-id: ${{ vars.ORBITKIT_APP_ID }}
```

### Deploy when policy files change

```yaml
name: Deploy on Policy Update
on:
  push:
    branches: [main]
    paths:
      - 'privacy-policy.json'
      - 'support-page.json'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: OrbitKit-io/OrbitKit-Deploy@v1
        id: deploy
        with:
          api-key: ${{ secrets.ORBITKIT_API_KEY }}
          app-id: ${{ vars.ORBITKIT_APP_ID }}

      - name: Print site URL
        run: echo "Deployed to ${{ steps.deploy.outputs.site-url }}"
```

### Deploy with the OrbitKit CLI

If you need to update policy data before deploying, use the [OrbitKit CLI](https://github.com/OrbitKit-io/OrbitKit-CLI) in an earlier step:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      ORBITKIT_API_KEY: ${{ secrets.ORBITKIT_API_KEY }}
      ORBITKIT_APP_ID: ${{ vars.ORBITKIT_APP_ID }}
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v7
        with:
          node-version: 22

      - name: Update privacy policy
        run: npx @orbitkit-io/cli policy set privacy-policy.json

      - name: Deploy
        uses: OrbitKit-io/OrbitKit-Deploy@v1
        with:
          api-key: ${{ secrets.ORBITKIT_API_KEY }}
          app-id: ${{ vars.ORBITKIT_APP_ID }}
```

## Security

- **API key as secret**: Always store your API key as a [GitHub secret](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions), never hardcode it in workflows
- **Secret scanning**: OrbitKit API keys use the `ok_` prefix, which is [auto-detected by GitHub secret scanning](https://docs.github.com/en/code-security/secret-scanning) if accidentally committed
- **No script injection**: All inputs are passed as environment variables, not interpolated in shell commands

## License

[Apache License 2.0](LICENSE) © OrbitKit, Inc.
