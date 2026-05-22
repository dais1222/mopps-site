# 0円選挙.com / 株式会社MOPPs 公式サイト

京都大学大学院生発の選挙支援サービス「0円選挙.com」（株式会社MOPPs）の公式Webサイトのソースコードです。

## 構成

```
.
├── index.html            メインのHTMLファイル（全ページの内容）
├── netlify.toml          Netlifyの設定ファイル（キャッシュ・セキュリティヘッダ）
├── images/assets/        画像アセット
│   ├── logo-mark.png       ロゴマーク
│   ├── hero-group.jpg      ヒーロー画像（集合写真）
│   ├── mission-illust.jpg  ミッション欄イラスト
│   ├── poster-sample.jpg   選挙ポスター見本
│   ├── flyer-sample.jpg    選挙ビラ見本
│   ├── flow-diagram.jpg    流れ図解
│   ├── service02-docs.svg  事業内容02用ビジュアル
│   ├── service04-ai.svg    事業内容04用ビジュアル
│   └── business-*.jpg      事業内容01/03/05用写真
├── .gitignore
└── README.md
```

## 公開URL

- 本番：https://mopps.co.jp
- ステージング：https://[netlify-default-url].netlify.app

## デプロイ

mainブランチへのpushで Netlify が自動デプロイします。

## 編集方法

`index.html` は単一ファイルにHTML・CSS・JavaScriptがすべて含まれています。
VS Code等で開き、文字を編集→保存→`git push` するだけでサイトが更新されます。

画像を差し替える場合は `images/assets/` 内の同名ファイルを上書きしてください。

## 連絡先

株式会社MOPPs
- TEL: 050-8885-6420
- Mail: senkyo@mopps.co.jp
