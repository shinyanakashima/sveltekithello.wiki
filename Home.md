# 概要
SvelteKitを使った開発や公開方法のメモ。

# 手順
## Git管理からgithub pagesにdeployするまで

```bash
gh auth login
cd sveltekithello
git init
git add .

gh repo create sveltekithello --public --push -s .
```
