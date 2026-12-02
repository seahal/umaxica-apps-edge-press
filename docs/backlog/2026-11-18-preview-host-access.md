# プレビューのホスト名と公開範囲

状態は判断待ち。監査時の評価は「要確認」。

12 個の Worker で version preview が有効。Host 許可式は改名前の Worker 名に基づくため、新名の標準プレビューでは動的ルートが 421 になる構成。静的ファイルの配布はこの検査より先に行われる。Cloudflare Access の適用状況は未確認。

## 後日判断すること

プレビューを誰が使うかを決め、実際のホスト名、DNS、Access の対象、Worker の Host 許可設定を照合する。

## 判断時の確認項目

意図した利用者について静的ファイルと動的ページの両方が同じ公開方針に従い、正規の本番ホストが引き続き使えることを確認する。

[Host 許可式](../../app/docs/src/lib/publishing-host-policy.ts)・[プレビュー設定](../../app/docs/wrangler.jsonc)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
