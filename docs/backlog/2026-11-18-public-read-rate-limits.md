# 匿名リクエストによる Rails の負荷上限

状態は判断待ち。監査時の評価は「要確認」。

公開記事と readiness に対する制限は各 Worker・IP・Cloudflare 拠点ごとに2,000回／60秒の近似値で、binding が欠けると処理を続行する。定型の probe 3種は制限対象外。Rails 全体の同時実行数や大きなページ番号の DB コストは未確認。

## 後日判断すること

WAF、Worker、Rails の各層で現に効いている制限を照合し、共有する Rails の容量に見合うか、binding 欠落時と probe の扱いを変えるか決める。

## 判断時の確認項目

想定する記事・監視トラフィックと各層の制限値を対応づけ、上流を保護する層と監視が継続できる条件を記録する。

[レート制限の実装](../../app/docs/src/lib/rate-limit.ts)・[適用対象の判定](../../app/docs/src/request-handler.ts)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
