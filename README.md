# 利用規約・プライバシーポリシー（GitHub Pages で公開する）

リポジトリ `yuta-bea/tryown-legal`（公開）。Bodygraph（`bodygraph-legal`）と同じ形（2026-12-23 オーナー）。

```
https://yuta-bea.github.io/tryown-legal/terms.html      利用規約
https://yuta-bea.github.io/tryown-legal/privacy.html    プライバシーポリシー
https://yuta-bea.github.io/tryown-legal/support.html    サポート（App Store Connect の必須項目）
```

アプリでは `app/src/lib/config.ts` の `TERMS_URL`・`PRIVACY_URL`・`SUPPORT_URL` から開く（JS の値なのでビルドし直しは要らない）。

## 連絡先

`hukutukuru@gmail.com`（2026-12-23 オーナー）。変えるときは `index.html` / `terms.html` / `privacy.html` / `support.html` の4ファイルすべてを直す。

## 中身について

- プライバシーポリシーの「取得する情報」は、データベースの表（`engineering/db/migrations`）と `app/src/state/sync.ts` で送っている項目から書いた。項目を足したらここも足す
- 「写真を AI に送ることについて」は、アプリの同意の画面（`app/src/components/AiConsent.tsx`）と同じ内容。どちらかを変えたら両方直す
- 利用規約の2章（AI で作る写真は実際と違うことがある）と3章（店での撮影・他人が写った写真）は、このアプリに固有の章
- サブスクリプションの自動更新・解約方法（4章）は Apple が表示を求めている項目
