# 本番 Worker から接続する Rails 環境

状態は判断待ち。監査時の評価は「高」。

全12ユニットで本番と開発の VPC Service ID が一致する。設定には開発者端末の Rails を使う経緯が記載されている。開発用の記事が本番に混入した事実は未確認。

## 後日判断すること

現在の本番リビジョンの接続先と、本番専用の Rails、トンネル、VPC Service の準備状況を確認し、切替時期を決める。

## 判断時の確認項目

切替を選んだ場合は、各 Worker の環境別 binding と接続先を照合し、本番向けの公開記事を取得できることを確認する。

[環境別の接続先定義](../../tools/workers-manifest.json)・[Worker 設定](../../app/docs/wrangler.jsonc)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
