# 静的レスポンスの HSTS

状態は判断待ち。監査時の評価は「低」。

動的レスポンスは HSTS を返すが、静的配布用の `_headers` には指定がない。ローカルプレビューの service worker と favicon でも HSTS が欠けていた。本番ゾーンでの付与状況は未確認。

## 後日判断すること

本番で静的・動的レスポンスのヘッダーと HTTP から HTTPS への転送を照合し、HSTS を Worker の配布設定とゾーンのどちらで保証するか決める。

## 判断時の確認項目

選んだ設定で静的ファイルと HTML の両方が ADR 021 の方針を満たすことを確認する。監査時に実行できなかった Hurl 契約は `libxml2.so.2` を利用できる環境で再確認できる。

[静的ヘッダー](../../app/docs/public/_headers)・[HSTS の決定記録](../../adr/021-hsts-preload.md)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
