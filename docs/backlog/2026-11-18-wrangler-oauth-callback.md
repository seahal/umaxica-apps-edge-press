# Wrangler OAuth コールバックの待ち受け範囲

状態は判断待ち。監査時の評価は「中」。

運用者用の通常ログインは `0.0.0.0:8976` で待ち受ける。運用文書は loopback を想定している。Wrangler は state と PKCE を使い、遠隔操作用の device grant も用意されている。

## 後日判断すること

通常ログインに loopback 以外の待ち受けを必要とする運用があるか。SSH や別端末からの操作には既存の device grant が使えるか。

## 判断時の確認項目

選んだ通常フローの待ち受けアドレスと文書が一致し、必要な端末構成でログインが完了することを確認する。

[ログインスクリプト](../../scripts/wrangler-login)・[Wrangler 認証の運用](../development/wrangler-authentication.md)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
