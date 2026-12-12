# Contributing

日本語の製品概要は [README.ja.md](README.ja.md) です。貢献の手順は英語で書きます。

Thank you for considering a change. This repository is maintained by review, not by volume. Read this file before you open a pull request.

## Before you write code

- Search open issues. For any non-trivial change, open an issue or comment on an existing one and claim it before you open a pull request. A typo or a similarly small documentation fix may skip this. A change to behavior, tests, dependencies, or more than a few lines of docs is non-trivial.
- One focused change per pull request. Split unrelated edits.
- Do not add a dependency until the change has been discussed in the issue or in the pull request and a maintainer has agreed.
- Do not commit secrets, credentials, tokens, connection strings, or personal data. Do not attach real workbooks that contain private or financial information. Use the generated samples or a synthetic fixture.
- Do not submit generated or bulk AI-dumped code that you have not reviewed. You must be able to explain the diff. Maintainers may close a pull request that is an unreviewed dump.

## Branches

Use a short lowercase name:

```
<type>/<short-description>
```

`type` is one of `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `perf`, `ci`. Example: `fix/export-fail-closed`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <imperative subject>
```

Examples: `fix(parse): reject truncated models`, `docs: describe private mode`.

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `perf`, `ci`.

## Checks

Run these locally before you open the pull request. They are the commands in `package.json`. CI (`.github/workflows/ci.yml`) runs them on pull requests and on pushes to `main`, and also runs integration tests, a LibreOffice check, a corpus subset, and `npm run validate:fixes`.

```bash
npm run typecheck
npm run lint
npm run test:unit
npm run build
```

If the change touches the database, uploads, jobs, or route handlers, also run `npm run test:integration` against PostgreSQL. Say in the pull request when you could not run it.

Node.js 22 matches CI. `npm run test:unit` does not include `tests/japan-top5.test.ts`.

## Review

Every pull request needs maintainer review before merge. `CODEOWNERS` requests `@Jithin-J-Nair`.

Maintainers may close a pull request that skips an issue for non-trivial work, mixes unrelated changes, fails the local checks, adds a dependency without agreement, includes secrets or personal data, or lands generated code the author cannot explain.

## Security

Do not file a vulnerability in a public issue. Use GitHub **Report a vulnerability**. See [SECURITY.md](SECURITY.md).

## Conduct

[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies to issues, pull requests, and other project spaces.
