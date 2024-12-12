# 概要
SvelteKitを使った開発や公開方法のメモ。

# 手順
## Git管理からgithub pagesにdeployするまで

ローカルリポジトリでの作業
```bash
gh auth login
cd sveltekithello
git init
git add .
git commit -m "first commit"
```

リモートリポジトリの作成
```bash
gh repo create sveltekithello --public --push -s .
```
