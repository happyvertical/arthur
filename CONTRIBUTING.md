# Contributing to Arthur

Thanks for your interest. Arthur is MIT licensed and not released yet, so the code changes
often.

## Run it

You need Node 26 and pnpm 11.

```sh
pnpm install
pnpm dev          # homepage (apps/web)
pnpm dev:app      # app on http://localhost:4910 (apps/app)
```

To give the app an assistant key, copy `apps/app/.env.example` to `apps/app/.env`. Never commit
`.env`.

## Checks to pass

```sh
pnpm lint
pnpm typecheck
pnpm build
pnpm test:app
```

## Pull requests

- Open a pull request against `main`. Do not push to `main`.
- Use [conventional commits](https://www.conventionalcommits.org/), for example
  `fix(app): handle empty database`.
- Keep changes focused, and update docs that your change affects.
- Link the issue with `Refs #123`.
- Do not commit secrets or private data.

## Shared toolkit

Bugs or changes in the shared `@happyvertical/smrt-*` packages belong in
[happyvertical/smrt](https://github.com/happyvertical/smrt), not here.

## Questions and bugs

See [SUPPORT.md](SUPPORT.md). For vulnerabilities, see [SECURITY.md](SECURITY.md).

## License

By contributing, you agree your contributions are licensed under the MIT license in
[LICENSE](LICENSE).
