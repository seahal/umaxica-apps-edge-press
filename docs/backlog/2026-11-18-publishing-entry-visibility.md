# 公開記事の ID と公開条件の照合

状態は判断待ち。監査時の評価は「要確認」。

Edge は掲載面・対象ドメイン区分・言語を照合する。要求した ID と返却された ID の一致、公開開始時刻、下書きの除外は Rails 側の契約に依存する。Rails が非公開記事に 403、不存在に 404 を返す場合は Edge からも差が見える。誤配信や非公開記事の存在推測は未確認。

## 後日判断すること

Rails の一覧・詳細で使う公開条件と非公開時の応答を確認し、Edge でも ID の一致を検査するか決める。

## 判断時の確認項目

公開中・予約公開・下書き・不存在の期待結果と、上流が別 ID を返した場合の扱いを、Rails と Press の担当間で合意する。

[公開記事の契約](../development/publishing-read-path.md)・[応答照合](../../app/docs/src/lib/publishing-api.ts)・[表示データへの変換](../../app/docs/src/lib/publishing-data.ts)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
