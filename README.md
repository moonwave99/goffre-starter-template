# Goffre starter template

[Goffre][goffre] static generator starting template

## Local development

Install deps and start [the local watcher/server](http://localhost:1234):

```txt
pnpm i
pnpm start
```

## Build

Pass the production `URL` and `MODE=prod` as environment variables in order to generate full absolute URLs:

```txt
URL=https://acme.com MODE=prod pnpm build
```

## Deploy via Github Actions

See above regarding environment variables. This is an example Github Pages deploy workflow:

```yaml
name: Deploy to GitHub Pages

on:
  repository_dispatch:
  push:
    branches:
      - main

env:
  MODE: prod
  URL: <your website production url, e.g. https://acme.com>

jobs:
  build:
    name: Build Site
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 10
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm

      - name: Install dependencies
        run: pnpm install
      - name: Build website
        run: pnpm run build

      - name: Upload Build Artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    name: Deploy to GitHub Pages
    needs: build

    # Grant GITHUB_TOKEN the permissions required to make a Pages deployment
    permissions:
      pages: write # to deploy to Pages
      id-token: write # to verify the deployment originates from an appropriate source

    # Deploy to the github-pages environment
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

[goffre]: https://github.com/moonwave99/goffre
