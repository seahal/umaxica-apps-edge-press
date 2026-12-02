# 認証サービスと Rails 管理権限の確認引き継ぎ

状態は判断待ち。監査時の評価は「担当サービスで要確認」。

Press は匿名の公開 Worker で、管理リンクの遷移先は Rails。利用者アカウント、セッション、トークン失効、管理操作の認可については、今回の Press 監査から結論を出せない。

## 後日判断すること

担当リポジトリを特定し、次の範囲の確認を依頼するか決める。

## 引き継ぐ確認範囲

登録・メール確認・リセット・招待のサーバー側検証、送信制限とトークンの期限・単回利用性。JWT の署名・issuer・audience・期限と OAuth redirect URI の環境分離。ログアウト・無効化・削除・パスワード／権限変更後の既発行資格情報の扱い。CMS の読み書きにおける本人・テナント・管理権限の検査。

[Rails と Press の責任分担](../development/publishing-read-path.md)・[管理リンクの実装](../../app/docs/src/lib/publishing-management.ts)・[2026-11-18 の監査記録](../../evidence/2026-11-18-press-security-review.md)
