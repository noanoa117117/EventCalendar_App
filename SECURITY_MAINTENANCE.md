# 依存関係のセキュリティ保守

Node.js 22.24.0 と npm 10.9.9 で lockfile を更新しました。Node.js 22・24・26 系の最低バージョンを、[12月のセキュリティリリース](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)に揃えました。

## 継続対応

`npm audit fix` で互換範囲の間接依存を更新しました。`@node-minify/terser` が 5.46.0 を固定しているため、この依存元に限定した override で [GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44) の修正版を指定し、5.51.4 に更新しました。依存元が修正版に更新した時点で override の削除と再監査を行います。

`@node-minify/core` 配下の `glob` も修正版に限定するoverrideを維持している。上流が修正版を指定したら、該当overrideを外して再監査する。React Server Componentsの修正時は、RSC実装を同梱するNext.js側の更新も確認する。

## 2026-12-12の監査と検証

| 監査範囲 | 更新前 | 更新後 |
| --- | --- | --- |
| `npm audit` | 27（Critical 1、High 6、Moderate 20） | 0 |
| `npm audit --omit=dev` | 11（Critical 1、High 3、Moderate 7） | 0 |

更新前はコミット `13a2831` の lockfile を同日に再監査した実測値です。

Node.js 22.24.0 で `npm ci --no-audit`、`npm test`（87件）、`tsc --noEmit`、`npm run lint`、`npm run build`、`npm run build:worker` が成功しました。Next.js の `middleware` 非推奨警告が引き続き表示されます。

再確認は `.nvmrc` のNode.jsで行う。デプロイ前後の認証・権限確認は [README.md](./README.md) を参照する。
