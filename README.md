# アセポタ導入手順書 GitHub Pages公開手順

`index.html` は、2026-12-29に書き出したWeb手順書（51,401バイト）そのままです。
外部参照はGoogle Fontsのみで、画像や別ファイルは不要です。

## 推し: 手順書専用の公開リポジトリを作る

製品コードのリポジトリには入れないでください。GitHub FreeではGitHub Pagesは公開リポジトリでのみ使えるため、製品リポジトリを公開に変える必要が出てしまいます。手順書だけを入れた別リポジトリなら、公開されても手順書のみです。

1. GitHubで新規リポジトリを作成（例: `asepota-guide`、Public、READMEは無しでOK）
2. このフォルダの `index.html` をリポジトリのルートにアップロード
   （Add file → Upload files。ファイル名は `index.html` のまま）
3. リポジトリの Settings → Pages → Build and deployment
   - Source: Deploy from a branch
   - Branch: `main` / `(root)` → Save
4. 数分後、`https://<ユーザー名>.github.io/asepota-guide/` で表示されます

## 更新するとき

新しいHTMLを書き出したら、名前を `index.html` にして同じリポジトリへ上書きアップロードするだけです。URLは変わりません。

## リンクを貼る文面（URL発行後）

Discord #使い方 用:

```text
【Web版 導入手順書】
ミッション形式でSTEP0から順番にチェックしながら進められます。
https://<ユーザー名>.github.io/asepota-guide/
```

BOOTH商品説明用:

```text
■ 導入手順書（Web版）
購入前に手順を確認できます。STEP0から順番に進めるミッション形式です。
https://<ユーザー名>.github.io/asepota-guide/
```
