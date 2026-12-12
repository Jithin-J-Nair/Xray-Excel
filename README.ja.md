# X-RAY://EXCEL

乱れた Excel ブックの構造上の問題をスキャンし、修正を確認してからコピーをダウンロードします。原本は上書きしません。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black)](https://nextjs.org/)
[![CI](https://github.com/Jithin-J-Nair/Xray-Excel/actions/workflows/ci.yml/badge.svg)](https://github.com/Jithin-J-Nair/Xray-Excel/actions/workflows/ci.yml)

**Language / 言語:** [English](README.md) · [日本語](README.ja.md)

このリポジトリは英語と日本語の両方に対応します。画面の EN / JP 切り替えに加え、空白・全角・日付／数値の文字列向けの日本向け清掃パックがあります。

## これは何か

X-RAY://EXCEL は、経理・業務向けブックのための決定的なスキャンツールです。同じモデル・ツール・設定なら、差分と出力は同じになります。適用は新しいファイルへの書き込みであり、Excel の代替でも財務のサインオフでもありません。

解析エンジンは同型の TypeScript です。**プライベートモード**はブラウザ内で解析し、原本のバイトはこの端末に残します。解析結果の記録は API に保存されるため、アプリの起動には PostgreSQL が必要です。**サーバーモード**はファイル本体をアップロードし、サーバー適用の Undo でそのアップロードを復元できます。

## なぜ使うか

循環参照、外部リンク、揮発性の数式、結合セル、重複行、日付や数値に見える文字列は、手作業だと見落としやすいです。日本語のブックでは全角文字や空白も重なります。黙って書き換えるより、検出とセル差分を見て、残すものだけ適用する方が安全です。

## 主な機能

| 機能 | 内容 |
|---|---|
| 構造スキャン | 下記 18 種別 |
| 日本向け清掃 | 「修正と確認」で、検出があるとき T007 / T009 / T010 / T013 をオン |
| かんたん清掃 | T007 と T009 だけをオン |
| 数式マップ | 依存グラフ。リンク先ブックを一緒に渡すとファイル間・外部の辺も扱う |
| 確認して残してダウンロード | セル単位の変更前後。適用はコピーへのみ書き込み |
| 役割別チェック | 概要で経理・予算・請求に絞り込み。構造ビューであり財務サインオフではない |
| 監査 | 操作履歴。サーバー適用は逆変更ログを残す。Undo はアップロード原本を復元 |
| 追加の整え | 任意の書式・表示形式の提案。LibreOffice または Windows Excel COM でコピー上の再計算と値差分 |
| サンプル | スキャン画面から Monster ブックと日本語の乱れたブックを生成 |

受け付ける拡張子: `.xlsx`, `.xlsm`, `.xlsb`, `.xls`, `.csv`, `.tsv`, `.txt`, `.json`, `.ndjson`。ExcelJS によるスタイル読み取りは `.xlsx` のみです。マクロ有効ブックや、縮小モデルが保てない OOXML 機能は、黙って落とさず XLSX 出力を拒否します。フォルダ選択は 12 ファイルまでです。

### やらないこと

- 財務・業務上の正しさは証明しません。
- 「修正と確認」の中では Excel の計算エンジンを動かしません。
- VBA、Power Query、ピボット、グラフ、独自のアップロードルールは修復しません。
- 再計算には LibreOffice（`soffice`）または Windows 版デスクトップ Excel が必要です。LibreOffice は Excel 互換ではありません。
- Basic Auth は共有の入口であり、利用者ごとの権限ではありません。

## 技術スタック

| 区分 | 内容 |
|---|---|
| アプリ | Next.js 16、React 19、TypeScript 5.9 |
| UI | Tailwind CSS 4。`public/assets/` のインターフェースキット |
| データ | PostgreSQL、Drizzle ORM、`pg` |
| ブック | `@redoper1/xlsx-js-style`、ExcelJS |
| グラフ配置 | dagre |
| テスト | `tsx` 経由の `node:test` |
| CI | Node.js 22、PostgreSQL 16、LibreOffice Calc。`.github/workflows/ci.yml` |

## クイックスタート

CI と同じ Node.js 22 を使います。PostgreSQL を起動してください。

`npx drizzle-kit push` は `drizzle.config.json` の URL を読みます。アプリは `DATABASE_URL` を読みます。`DATABASE_URL` はその同じデータベースを指してください。値はコミットしないでください。

```bash
npm install
npx drizzle-kit push
npm run dev
```

`http://localhost:3000` を開きます。

1. ヘッダーの **EN / JP** を切り替えます。選択はブラウザに残ります。
2. スキャンを開始するか、Monster サンプルまたは日本語サンプルを生成します。
3. **概要**、**数式マップ**、**問題**を見てから **修正と確認** を開きます。
4. **日本向け清掃** または **かんたん清掃** のあと、プレビューし、残すかスキップして、適用してダウンロードします。
5. サーバースキャンでは、LibreOffice または Windows Excel があるとき **追加の整え** でコピー上の再計算ができます。

開発時は `XRAY_BASIC_AUTH_USER` と `XRAY_BASIC_AUTH_PASSWORD` が未設定ならリクエストは通ります。本番でどちらかが無いと 503 になります。

## 設定

名前だけを書きます。コード側の既定は引用したファイルにあります。Next.js は `dev` / `build` / `start` でローカルの `.env` を読みます。`npm run worker` はそのファイルを読みません。同じ名前をプロセスの環境に渡してください。

| 名前 | 役割 |
|---|---|
| `DATABASE_URL` | 必須。PostgreSQL 接続文字列（`src/db/index.ts`） |
| `NODE_ENV` | `production` のとき認証のフェイルクローズが有効 |
| `XRAY_BASIC_AUTH_USER` | 共有 Basic Auth のユーザー。本番ではパスワードとセットで必須 |
| `XRAY_BASIC_AUTH_PASSWORD` | 共有 Basic Auth のパスワード。本番ではユーザーとセットで必須 |
| `XRAY_DATA_DIR` | ファイル保存先。データベースと一緒に永続化する（`src/lib/server/storage.ts`） |
| `XRAY_RETENTION_DAYS` | サーバーモードのアップロードと解析を残す期間（`src/lib/server/retention.ts`） |
| `XRAY_MAX_FILE_BYTES` | アップロードサイズの上限（`src/lib/server/storage.ts`） |
| `XRAY_JOB_HEARTBEAT_MS` | 解析ジョブのハートビート（`src/lib/server/jobs.ts`） |
| `XRAY_JOB_STALE_MS` | ワーカーが古いジョブを回収できるまでの時間（`scripts/worker.ts`） |
| `XRAY_WORKER_POLL_MS` | ワーカーのポーリング間隔（`scripts/worker.ts`） |
| `XRAY_WORKER_BATCH_SIZE` | 1 ループで引き受けるジョブ数（`scripts/worker.ts`） |
| `LIBREOFFICE_PATH` | 任意。`soffice` のパス |
| `POWERSHELL_PATH` | 任意。Windows Excel COM 確認用の PowerShell のパス |
| `BASE_URL` | `scripts/validate-fixes.mjs` の起点 URL |

[`.env.example`](.env.example) を `.env` にコピーし、値は手元だけで埋めてください。

本番では HTTPS を使い、`XRAY_DATA_DIR` を永続化し、恒久ジョブが要るときは `npm run worker` を動かします。Basic Auth は多ユーザー IAM ではありません。

## ディレクトリ

```
src/app/            ページとルートハンドラ
src/components/     UI（EN/JP の文言を含む）
src/lib/excel/      解析・変換（T001–T013）・直列化
src/lib/server/     ジョブ、保存、保持
src/db/             Drizzle のスキーマとクライアント
tests/              node:test の単体・結合
scripts/            ワーカー、コーパス、LibreOffice、Excel COM、通し確認
docs/               追加機能の状態、API、検証表、リリース記録
public/assets/      アプリが読み込むインターフェースキット
.github/workflows/  CI
```

リポジトリ内の詳しい文書: `docs/ENHANCEMENT_ENGINE_STATUS.md`、`docs/ENHANCEMENT_API.md`、`docs/ENHANCEMENT_VALIDATION_MATRIX.md`、`docs/RELEASE_BENCHMARK.md`。

## 修正ツール（T001–T013）

| ID | グループ | 内容 | 安全性 |
|---|---|---|---|
| T001 | 整理 | 繰り返し定数を Parameters シートへ | 要確認 |
| T002 | 整理 | 列の多数派パターンに数式を揃える | 要確認 |
| T003 | 低減 | 外部リンクを保存値に置き換え | 要確認 |
| T004 | 低減 | 揮発性関数をキャッシュ値で固定 | 要確認 |
| T005 | 整理 | 結合セルを解除 | 要確認 |
| T006 | 整理 | 壊れた／重複した名前付き範囲を削除 | 比較的安全 |
| T007 | 清掃 | 空白除去 | 比較的安全 · かんたん清掃 · 日本向け清掃 |
| T008 | 清掃 | 完全重複行を削除 | 要確認 |
| T009 | 清掃 | 全角→半角（NFC） | 比較的安全 · かんたん清掃 · 日本向け清掃 |
| T010 | 清掃 | 日付文字列→日付セル | 比較的安全 · 日本向け清掃 |
| T011 | 低減 | IFERROR でエラーを隠す（論理は直さない） | 要確認 |
| T012 | 低減 | 循環の鎖で 1 セルを固定して切断 | 要確認 |
| T013 | 清掃 | 数値文字列→数値 | 比較的安全 · 日本向け清掃 |

**かんたん清掃** は T007 + T009 のみです。**日本向け清掃** は、検出があるときの T007 + T009 + T010 + T013 です。

検出種別: `CIRCULAR_REF`、`VOLATILE_FUNCTION`、`EXTERNAL_LINK`、`HARDCODED_NUMBER`、`MERGED_CELLS`、`HIDDEN_SHEET`、`INCONSISTENT_FORMULA`、`BROKEN_NAMED_RANGE`、`ERROR_CELL`、`DUPLICATE_ROWS`、`MIXED_TYPES`、`WHITESPACE`、`UNICODE_FULLWIDTH`、`DATE_AS_TEXT`、`NUMBER_AS_TEXT`、`ENCODING`、`EMPTY_SHEET`、`LONG_FORMULA`。

## API

| メソッド | パス | 用途 |
|---|---|---|
| `POST` | `/api/upload` | マルチパートアップロード |
| `POST` | `/api/analysis` | サーバースキャン開始 |
| `POST` | `/api/analysis/import` | プライベートモードの結果を保存（JSON のみ。ファイル本体は端末に残る） |
| `GET` | `/api/analysis/:id` | 結果、ジョブ、監査 |
| `POST` | `/api/analysis/:id/preview` | ツールの差分プレビュー |
| `POST` | `/api/analysis/:id/apply` | 残した変更の適用と書き出し |
| `POST` | `/api/analysis/:id/enhancement` | 追加の整えと再計算 |
| `GET` | `/api/jobs/:id` | ジョブ状態と出力 |
| `GET` | `/api/outputs/:id/download` | 生成ファイルのダウンロード |
| `POST` | `/api/undo/:applyId` | アップロードの復元 |
| `POST` | `/api/samples` | `monster` または `jp` のデモ |
| `GET` | `/api/health`、`/api/ready` | プローブ。Basic Auth の対象外 |

エラー形式は `{ errorCode, message, retryable, details? }` です。

## 開発

```bash
npm run typecheck
npm run lint
npm run test:unit
npm run test:integration   # PostgreSQL が必要
npm run build
npm start
npm run worker
```

`npm run test:unit` が実行するのは `package.json` のそのスクリプトに列挙されたファイルです。`tests/japan-top5.test.ts` はリポジトリにありますが、そのスクリプトには入っていません。

任意の確認（CI との対応も記します）:

```bash
npm run verify:libreoffice    # soffice が必要。CI は LibreOffice Calc を入れる
npm run verify:corpus:ci      # 生成コーパスの部分集合。CI で実行
npm run verify:excel-com      # Windows 版デスクトップ Excel のみ。Linux CI では未実行
npm run validate:fixes        # アプリが起動していること
```

## ロードマップ

未完了の issue です。一部は途中まで実装があり、issue は残作業を表します。

| Issue | 残っていること |
|---|---|
| [#1](https://github.com/Jithin-J-Nair/Xray-Excel/issues/1) | 現在の「追加の整え」を超える書式テーマ |
| [#3](https://github.com/Jithin-J-Nair/Xray-Excel/issues/3) | 業務を踏まえたデータ品質ルール。読み取り専用のプロファイルはある。検出は自動適用しない |
| [#4](https://github.com/Jithin-J-Nair/Xray-Excel/issues/4) | OOXML の保持。検査はフェイルクローズする。グラフ、ピボット、VBA、署名の完全な保持は未了 |
| [#5](https://github.com/Jithin-J-Nair/Xray-Excel/issues/5) | 書式と構造を含む Undo。サーバーの Undo は現状アップロードの復元 |
| [#6](https://github.com/Jithin-J-Nair/Xray-Excel/issues/6) | 12 ファイルのフォルダ選択を超えるバッチ。中断、恒久ジョブ、大きい規模でのファイルごとの結果 |
| [#7](https://github.com/Jithin-J-Nair/Xray-Excel/issues/7) | より広い再現用ブック。生成コーパスと LibreOffice 確認はある。Windows Excel COM は手動 |
| [#8](https://github.com/Jithin-J-Nair/Xray-Excel/issues/8) | 形式ごとの互換とフェイルクローズの一覧を文書として公開すること |

## 貢献

プルリクエストの前に [CONTRIBUTING.md](CONTRIBUTING.md) を読んでください。自明でない変更は、先に issue を開くか担当を宣言してください。脆弱性の報告は [SECURITY.md](SECURITY.md)、コミュニティでの振る舞いは [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) です。

## ライセンス

[MIT](LICENSE)。Copyright (c) 2026 Jithin J Nair。

## 作者

Built by [Jithin J Nair](https://github.com/Jithin-J-Nair).
