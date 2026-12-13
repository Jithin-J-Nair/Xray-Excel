# X-RAY://EXCEL

Scan messy Excel workbooks for structural problems, preview every fix, and download a copy. The original file is never overwritten.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black)](https://nextjs.org/)
[![CI](https://github.com/Jithin-J-Nair/Xray-Excel/actions/workflows/ci.yml/badge.svg)](https://github.com/Jithin-J-Nair/Xray-Excel/actions/workflows/ci.yml)

**Live demo:** [https://xray-excel.vercel.app](https://xray-excel.vercel.app) (the hosted demo is access-protected)

![X-RAY://EXCEL landing page](docs/screenshot.png)

**Language / 言語:** [English](README.md) · [日本語](README.ja.md)

This repository is bilingual. The interface has an EN / JP toggle, and the scanner includes a Japan hygiene pack for spaces, full-width characters, and dates or numbers stored as text.

## What it is

X-RAY://EXCEL is a deterministic workbook scanner for finance and operations files. The same model, tools, and options produce the same diffs and exports. Apply writes a new file. It does not replace Excel, and it does not sign off on financial correctness.

The analysis engine is isomorphic TypeScript. **Private mode** parses and analyzes in the browser and keeps original bytes on the device. The analysis record is still stored through the API, so PostgreSQL is required to run the app. **Server mode** uploads the file bytes and can undo a server apply by restoring that upload.

## Why it matters

Workbooks accumulate circular references, external links, volatile formulas, merged cells, duplicate rows, and text that only looks like a date or a number. Japanese files add full-width characters and ideographic spaces. Reviewing those by hand is slow, and a silent rewrite is worse. This tool shows the finding, shows the cell diff, and keeps only the rows you accept.

## Key features

| Capability | What you get |
|---|---|
| Structural scan | 18 finding types, listed below |
| Japan hygiene | In Fix & preview, one action enables T007, T009, T010, and T013 when those findings exist |
| Quick clean | Enables only T007 and T009 |
| Formula map | Dependency graph, including cross-file and external edges when linked workbooks are uploaded together |
| Preview, keep, download | Cell-level before/after diffs. Apply writes a copy |
| Role check packs | Overview filters for Accounting (経理), Budget (予算), and Billing (請求). Structural views, not a finance sign-off |
| Audit | Activity log. Server apply stores a reverse change log. Undo restores the uploaded original |
| Extra polish | Optional formatting and number-format proposals. Recalculation runs on a copy with LibreOffice or Windows Excel COM, then shows a formula value-diff table |
| Samples | Monster workbook and a Japanese messy workbook, generated from the scan page |

Accepted inputs: `.xlsx`, `.xlsm`, `.xlsb`, `.xls`, `.csv`, `.tsv`, `.txt`, `.json`, `.ndjson`. ExcelJS style enrichment runs for `.xlsx` only. Macro-enabled workbooks and other OOXML features the reduced model cannot preserve fail closed on XLSX export instead of being dropped quietly. A folder selection is capped at 12 files.

### Limits

- Does not prove that a workbook is financially or operationally correct.
- Does not run Excel’s calculation engine inside Fix & preview.
- Does not repair VBA, Power Query, pivots, charts, or custom uploaded rules.
- Recalculation needs LibreOffice (`soffice`) or desktop Excel on Windows. LibreOffice is not Excel parity.
- Shared Basic Auth is a single gate, not per-user access control.

## Tech stack

| Piece | Choice |
|---|---|
| App | Next.js 16, React 19, TypeScript 5.9 |
| UI | Tailwind CSS 4. Interface kit under `public/assets/` |
| Data | PostgreSQL, Drizzle ORM, `pg` |
| Workbooks | `@redoper1/xlsx-js-style`, ExcelJS |
| Graph layout | dagre |
| Tests | `node:test` via `tsx` |
| CI | Node.js 22, PostgreSQL 16, LibreOffice Calc. See `.github/workflows/ci.yml` |

## Quick start

Use Node.js 22, the version CI uses. PostgreSQL must be running.

`npx drizzle-kit push` reads the URL in `drizzle.config.json`. The app reads `DATABASE_URL`. Point `DATABASE_URL` at that same database. Do not commit the value.

```bash
npm install
npx drizzle-kit push
npm run dev
```

Open `http://localhost:3000`.

1. Switch **EN / JP** in the header. The choice stays in the browser.
2. Start a workbook scan, or generate the Monster sample or the Japanese sample.
3. Read **Overview**, **Formula map**, and **Issues**, then open **Fix & preview**.
4. Use **Japan hygiene** or **Quick clean**, run the preview, keep or skip rows, then apply and download.
5. On a server scan, **Extra polish** can recalculate formulas on a copy when LibreOffice or Windows Excel is available.

In development, requests are open when `XRAY_BASIC_AUTH_USER` and `XRAY_BASIC_AUTH_PASSWORD` are unset. In production, missing either name returns 503.

## Configuration

Names only. Defaults, when the code has them, live in the files cited below. Next.js reads a local `.env` for `dev`, `build`, and `start`. `npm run worker` does not load that file; export the same names in the process environment.

| Name | Role |
|---|---|
| `DATABASE_URL` | Required. PostgreSQL connection string (`src/db/index.ts`) |
| `NODE_ENV` | `production` turns on the fail-closed auth check |
| `XRAY_BASIC_AUTH_USER` | Shared Basic Auth user. Required in production, together with the password |
| `XRAY_BASIC_AUTH_PASSWORD` | Shared Basic Auth password. Required in production, together with the user |
| `XRAY_DATA_DIR` | File store root. Persist it with the database (`src/lib/server/storage.ts`) |
| `XRAY_RETENTION_DAYS` | How long server-mode uploads and analyses are kept (`src/lib/server/retention.ts`) |
| `XRAY_MAX_FILE_BYTES` | Upload size cap (`src/lib/server/storage.ts`) |
| `XRAY_JOB_HEARTBEAT_MS` | Analysis job heartbeat (`src/lib/server/jobs.ts`) |
| `XRAY_JOB_STALE_MS` | When the worker may reclaim a stale job (`scripts/worker.ts`) |
| `XRAY_WORKER_POLL_MS` | Worker poll interval (`scripts/worker.ts`) |
| `XRAY_WORKER_BATCH_SIZE` | Jobs claimed per worker loop (`scripts/worker.ts`) |
| `LIBREOFFICE_PATH` | Optional path to `soffice` |
| `POWERSHELL_PATH` | Optional path to PowerShell for the Windows Excel COM check |
| `BASE_URL` | Base URL for `scripts/validate-fixes.mjs` |

Copy [`.env.example`](.env.example) to `.env` and fill values locally.

Production notes: serve the app over HTTPS, persist `XRAY_DATA_DIR`, and run `npm run worker` if you want the durable job poller. Basic Auth is not multi-user IAM.

## Project structure

```
src/app/            pages and route handlers
src/components/     UI, including EN/JP copy
src/lib/excel/      parse, analyze, transform (T001–T013), serialize
src/lib/server/     jobs, storage, retention
src/db/             Drizzle schema and client
tests/              node:test unit and integration tests
scripts/            worker, corpus, LibreOffice, Excel COM, end-to-end check
docs/               enhancement status, API, validation matrix, release benchmark
public/assets/      interface kit loaded by the app shell
.github/workflows/  CI
```

Further reading in the repo: `docs/ENHANCEMENT_ENGINE_STATUS.md`, `docs/ENHANCEMENT_API.md`, `docs/ENHANCEMENT_VALIDATION_MATRIX.md`, `docs/RELEASE_BENCHMARK.md`.

## Fix tools (T001–T013)

| ID | Group | Action | Safety |
|---|---|---|---|
| T001 | organize | Move repeated literals to a Parameters sheet | review |
| T002 | organize | Align column formulas to the majority pattern | review |
| T003 | mitigate | Replace live external links with saved values | review |
| T004 | mitigate | Freeze volatile functions to cached values | review |
| T005 | organize | Unmerge cells | review |
| T006 | organize | Remove broken or duplicate named ranges | usually safe |
| T007 | clean | Trim whitespace, including invisible spaces | usually safe · Quick clean · Japan hygiene |
| T008 | clean | Remove exact duplicate rows | review |
| T009 | clean | Full-width to half-width (NFC) | usually safe · Quick clean · Japan hygiene |
| T010 | clean | Date text to real date cells | usually safe · Japan hygiene |
| T011 | mitigate | Wrap errors in IFERROR (hides the error, does not fix the logic) | review |
| T012 | mitigate | Break a circular chain by freezing one cell | review |
| T013 | clean | Numeric text to real numbers | usually safe · Japan hygiene |

**Quick clean** is T007 + T009. **Japan hygiene** is T007 + T009 + T010 + T013 when those tools have findings.

Finding types: `CIRCULAR_REF`, `VOLATILE_FUNCTION`, `EXTERNAL_LINK`, `HARDCODED_NUMBER`, `MERGED_CELLS`, `HIDDEN_SHEET`, `INCONSISTENT_FORMULA`, `BROKEN_NAMED_RANGE`, `ERROR_CELL`, `DUPLICATE_ROWS`, `MIXED_TYPES`, `WHITESPACE`, `UNICODE_FULLWIDTH`, `DATE_AS_TEXT`, `NUMBER_AS_TEXT`, `ENCODING`, `EMPTY_SHEET`, `LONG_FORMULA`.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/upload` | Multipart upload |
| `POST` | `/api/analysis` | Start a server scan |
| `POST` | `/api/analysis/import` | Store a private-mode result (JSON only; file bytes stay on the device) |
| `GET` | `/api/analysis/:id` | Result, jobs, and audit |
| `POST` | `/api/analysis/:id/preview` | Tool preview diffs |
| `POST` | `/api/analysis/:id/apply` | Apply kept changes and export |
| `POST` | `/api/analysis/:id/enhancement` | Extra polish and recalculation |
| `GET` | `/api/jobs/:id` | Job status and outputs |
| `GET` | `/api/outputs/:id/download` | Download a generated file |
| `POST` | `/api/undo/:applyId` | Restore the upload |
| `POST` | `/api/samples` | `monster` or `jp` demo workbook |
| `GET` | `/api/health`, `/api/ready` | Probes. Not behind Basic Auth |

Errors use `{ errorCode, message, retryable, details? }`.

## Develop

```bash
npm run typecheck
npm run lint
npm run test:unit
npm run test:integration   # needs PostgreSQL
npm run build
npm start
npm run worker
```

`npm run test:unit` runs the files named in that script in `package.json`. `tests/japan-top5.test.ts` is in the tree and is not part of that script.

Optional checks, matching CI where noted:

```bash
npm run verify:libreoffice    # needs soffice; CI installs LibreOffice Calc
npm run verify:corpus:ci      # generated corpus subset; CI runs this
npm run verify:excel-com      # Windows desktop Excel only; not run in Linux CI
npm run validate:fixes        # app must already be running
```

## Roadmap

These are the open issues. Several already have a partial implementation; the issue is the remaining work.

| Issue | Remaining work |
|---|---|
| [#1](https://github.com/Jithin-J-Nair/Xray-Excel/issues/1) | Formatting themes beyond the current Extra polish preview and apply |
| [#3](https://github.com/Jithin-J-Nair/Xray-Excel/issues/3) | Business-aware data-quality rules. Read-only profiling exists; findings are not auto-applied |
| [#4](https://github.com/Jithin-J-Nair/Xray-Excel/issues/4) | OOXML preservation. Inspection fail-closes today; charts, pivots, VBA, and signatures are not fully preserved |
| [#5](https://github.com/Jithin-J-Nair/Xray-Excel/issues/5) | Richer undo for styles and structure. Server undo currently restores the upload |
| [#6](https://github.com/Jithin-J-Nair/Xray-Excel/issues/6) | Batch folders beyond the 12-file picker: cancellation, durable jobs, and per-file outcomes at larger scale |
| [#7](https://github.com/Jithin-J-Nair/Xray-Excel/issues/7) | Broader workbook fidelity fixtures. A generated corpus and LibreOffice check exist; Windows Excel COM stays manual |
| [#8](https://github.com/Jithin-J-Nair/Xray-Excel/issues/8) | A published per-format compatibility and fail-closed matrix |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Open or claim an issue first for any non-trivial change. [SECURITY.md](SECURITY.md) explains how to report a vulnerability. Behavior toward other people is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE). Copyright (c) 2026 Jithin J Nair.

## Author

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair).
