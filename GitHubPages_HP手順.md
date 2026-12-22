# GitHub Pages HP作成・更新手順

2026-12-22に実施した手順のまとめ。
公開URL：https://vvvnorinorinorivvv-glitch.github.io/
作業フォルダ：C:\development\work\hp

## 最初に1回だけやること

1. work\hp フォルダに index.html を置く
2. VSCodeでそのフォルダを開く（ファイル → フォルダーを開く）
3. ターミナルで Git 初期化と最初のコミット

```
git init
git add index.html
git commit -m "HP最初の1ページ"
```

4. GitHubで新しいリポジトリを作る
   - Repository name は「ユーザー名.github.io」にする
     （例：vvvnorinorinorivvv-glitch.github.io）
   - Public を選ぶ。READMEなどは追加しない
5. ターミナルで GitHub に上げる

```
git remote add origin https://github.com/ユーザー名/ユーザー名.github.io.git
git branch -M main
git push -u origin main
```

6. GitHub Pages を有効にする
   - リポジトリの Settings → Pages
   - Source：Deploy from a branch
   - Branch：main、フォルダ：/ (root) → Save
   - 「Your site is live at …」と出たら公開完了

## 更新するとき（毎回）

1. VSCodeで index.html を編集する
2. Ctrl+S で保存する
3. ターミナルでコミット＆プッシュ

```
git add index.html
git commit -m "変更内容を短く"
git push
```

4. 数分待って HP を再読み込みすると反映される

## 注意点

- Desktop.ini はコミットしない（git add index.html とファイル名を指定する）
- リポジトリ名がユーザー名と違うと、URLが
  https://ユーザー名.github.io/リポジトリ名/ になる
- 置換（Ctrl+H）は検索した文字だけが消える。
  括弧や文の残りは直接消す
- 反映まで数分かかることがある。慌てず再読み込みする
