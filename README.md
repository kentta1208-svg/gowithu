# GOWITHU ウェブサイト セットアップガイド

## 📁 ファイル構成

```
gowithu/
├── index.html          ← トップページ
├── tour-detail.html    ← ツアー詳細
├── past-tours.html     ← 過去の旅
├── leader-apply.html   ← リーダー応募
├── faq.html            ← よくある質問
├── style.css           ← 共通デザイン
├── netlify.toml        ← Netlify設定
├── admin/
│   ├── index.html      ← CMS管理画面
│   └── config.yml      ← CMS設定
└── content/            ← コンテンツデータ（CMSで自動生成）
    └── tours/
```

---

## 🚀 公開手順（約15分）

### STEP 1：GitHubにアップロード

1. [github.com](https://github.com) でアカウント作成（無料）
2. 右上「+」→「New repository」
3. Repository name に `gowithu` と入力 → 「Create repository」
4. 「uploading an existing file」をクリック
5. **gowithu フォルダの中身をすべて** ドラッグ＆ドロップ
6. 「Commit changes」をクリック

### STEP 2：Netlify に接続

1. [netlify.com](https://netlify.com) でアカウント作成（GitHubアカウントでOK）
2. 「Add new site」→「Import an existing project」
3. GitHub を選択 → `gowithu` リポジトリを選択
4. Build settings はそのまま → 「Deploy site」をクリック
5. 数秒後に URL が発行される（例：`https://gowithu-xxxx.netlify.app`）

### STEP 3：Netlify Identity を有効化（管理画面ログイン用）

1. Netlify のサイトダッシュボードを開く
2. 「Site settings」→「Identity」→「Enable Identity」をクリック
3. 「Git Gateway」→「Enable Git Gateway」をクリック
4. 「Invite users」からご自身のメールアドレスを招待
5. 届いたメールから「Accept invite」→ パスワード設定

### STEP 4：管理画面にアクセス

```
https://あなたのサイトURL/admin
```

例：`https://gowithu-xxxx.netlify.app/admin`

---

## ✏️ 管理画面でできること

| メニュー | 編集できる内容 |
|---|---|
| ⚙️ サイト基本設定 | キャッチコピー・LINE URL・ヒーロー画像など |
| ✈️ ツアー管理 | ツアー追加・編集・削除、画像アップロード |
| 📦 過去の旅 | 完売ツアーの管理 |
| 💬 リーダーの声 | テスティモニアルの追加・編集 |
| ❓ よくある質問 | FAQ の追加・編集・削除 |

---

## 🖼️ 画像の差し替え方法

### 管理画面から（おすすめ）
1. `/admin` にログイン
2. 編集したいコンテンツを開く
3. 画像フィールドの「Choose an image」をクリック
4. パソコンから画像をアップロード → 自動で反映

### HTMLファイルを直接編集する場合
```html
<!-- URL指定の場合 -->
<img src="https://あなたの画像URL" alt="説明">

<!-- ファイル指定の場合（images/フォルダに入れた場合）-->
<img src="images/your-photo.jpg" alt="説明">
```

---

## ❓ よくある質問

**Q：管理画面で保存したのに反映されない**
A：GitHubにコミットされてからNetlifyがビルドするまで1〜2分かかります。

**Q：独自ドメイン（gowithu.jp など）を使いたい**
A：Netlify の「Domain settings」から設定できます。

**Q：管理画面のURLを非公開にしたい**
A：Netlify Identity で「Registration」を「Invite only」に設定すれば、招待した人しかログインできません。
