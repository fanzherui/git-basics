---
title: Git 分支入門：開一條分支修改文章
date: 2026-12-14
tags:
  - Git
  - 版本控制
---

知道怎麼用 `git add`、`git commit` 和 `git push` 之後，我想解決下一個問題：如果文章已經上線，我要怎麼先在另一個分支修改，確認後再合回去？

Git 分支可以想成一個指向最新提交的名稱。在 `main` 上建立新分支時，兩個名稱一開始指向同一筆提交。接下來在新分支建立提交，只有新分支往前走，`main` 還停在原來的版本。

## 1. 開一條文章分支

在已有 `main` 分支和至少一筆提交的練習儲存庫中，先用 `git status` 確認工作目錄乾淨，再執行：

```text
git switch main
git switch -c article/revise-intro
git branch --show-current
```

最後一行會顯示 `article/revise-intro`。`git switch -c` 會建立分支並切換過去。

## 2. 儲存並檢查修改

以修改 `README.md` 的開頭為例。用編輯器存檔後執行：

```text
git add -- README.md
git diff --cached
git commit -m "調整文章開頭"
git log --oneline main..HEAD
```

最後一行會列出目前提交可追溯到、但 `main` 還沒有的提交。可以用它確認這次修改是否已經記在文章分支上。

## 3. 確認後合回主分支

如果只在本機練習，可以切回 `main`，再合併文章分支：

```text
git switch main
git merge --ff-only article/revise-intro
```

如果 `main` 可以直接沿著提交歷史往前走，Git 會把它移到文章分支的最新提交。這叫快速前進合併（fast-forward）。如果兩條分支各自有新提交，`--ff-only` 會拒絕合併，這時可以先用 `git log --oneline --graph --all` 查看歷史。

如果要走這個部落格的 GitHub 審查流程，則在文章分支提交後執行 `git push -u origin article/revise-intro`，再開一個目標為 `main` 的 Pull Request。預覽和審查完成後再合併，由 GitHub Actions 更新網站。

## 相關筆記

- [[git-basics|Git 使用指令概念]]介紹暫存、提交、遠端設定和第一次推送。
- [[learning-map|學習索引]]收錄網工班的主題筆記。

## 參考資料

- [Git 官方文件 · 建立與切換分支](https://git-scm.com/docs/git-switch)
- [Pro Git · 分支、合併與快速前進](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
