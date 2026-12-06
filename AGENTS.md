# AGENTS.md

Guide for coding agents working in this repository. Arthur is an MIT-licensed open source
desktop app. It is pre-alpha and not released.

## Layout

- `apps/web`: static SvelteKit homepage. `.github/workflows/deploy-site.yaml` deploys it to
  S3 and CloudFront on push to `main`.
- `apps/app`: the Arthur SvelteKit app, built on published `@happyvertical/smrt-*` packages.

Node 26, pnpm 11.

## Commands

```sh
pnpm install
pnpm dev          # homepage
pnpm dev:app      # app, http://localhost:4910
pnpm lint
pnpm typecheck
pnpm build
pnpm test:app     # in process, no containers
```

Run lint, typecheck, build, and test:app before opening a pull request.

## Rules

- Never push to `main`. Open a pull request and keep it up to date with the remote.
- Use conventional commits. Reference issues with `Refs #N`.
- Never commit or print secrets. `apps/app/.env` stays local.
- Never edit generated files; change their source and regenerate.
- Bugs in the shared toolkit go to issues in `happyvertical/smrt`, not workarounds here.
- Zero paid spend: no paid services, accounts, or resources.
- Desktop release, signing, and deploy are owner actions. Do not do them.
- Update docs affected by your change.
