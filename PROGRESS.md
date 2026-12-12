# 進捗管理

仕様は [REQUIREMENTS.md](./REQUIREMENTS.md)、設定・デプロイ手順は [README.md](./README.md) を参照。実環境の作業は実行記録またはユーザー報告をもとに更新する。

## 実環境で残る確認

- [ ] [マイグレーション手順](./README.md#2-dbスキーマを適用する)に従い、特に `0005`〜`0007`、`0009`、`0010`、`0012` の適用履歴を照合する。`0001`〜`0004`、`0008`、`0011` は適用報告あり。
- [ ] Cloudflare Workers・Accessの設定は実施記録がある。Custom Domainで実際のJWT、Supabaseセッションの保持、未許可・無効アカウントの拒否、ログアウトをE2Eで確認する。
- [ ] PC・モバイルでニックネーム設定、空き時間の下書き・保存・再読込・削除、他メンバー閲覧、プリセット管理、企画候補の再集計、イベント作成・参加・編集、管理画面の許可メール・ロール変更を確認する。モバイル月表示で同日の複数イベントから個別詳細を開けることも確認する。
- [ ] Google Calendarのトークン交換修正（`3cdaada`）が稼働環境に入っていることを確認し、同期に失敗した共有イベントの再同期を試す。
- [ ] Supabase休止対策のActions Secrets登録と実行結果を確認する。
- [ ] 実ブラウザE2Eで見つかった操作性の課題を整理する。

`0011` 適用後の共有イベントのキャンセル通知は本番でユーザー確認済み。Worker previewでは想定ホストの `/login` が200、JWTなしの保護対象ルートおよび不正Hostが403になることを確認済み。

## 保守上の判断

- [Edge互換middleware](./src/middleware.ts) は、WorkersのOpenNextでNode.js runtime固定のNext.js Proxyを使えなかったため採用した。Proxyへの移行を検討する際はWorkersで認証E2Eを再実施する。
- [DB型](./src/lib/database.types.ts) は手書き。スキーマ変更時に更新するか `supabase gen types typescript` で再生成する。テーブルの `Relationships: []` が欠けるとSupabaseクライアントの型推論が壊れる。
- 夜のビーチ装飾はCSSグラデーションと独立SVGに分け、横長の画面で単一SVGを引き伸ばした際の欠けや崩れを避ける。
