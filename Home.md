Welcome to the backlog-tamer wiki!

# release-drafter について
## 参考サイト
[このサイト](https://zenn.dev/kounoike/articles/20220211-easy-generate-release-notes)

## 導入時に苦労したこと
### `.github/workflows/release-drafter.yml` の書き方
最初は [公式 GitHub の Usage](https://github.com/release-drafter/release-drafter#usage) に書かれているものを丸コピーしたがそれだと実行時に下記のエラーが出てしまった。
```
ERROR: Validation Failed: {"resource":"Release","code":"invalid","field":"target_commitish"}
```

困っていたところ、公式 GitHub の [この issue](https://github.com/release-drafter/release-drafter/issues/1125) を発見。
[このコメント](https://github.com/release-drafter/release-drafter/issues/1125#issuecomment-1108163705) を参考に末尾に下記の 2 行を追記したら動いた。
```
with:
  commitish: main
```
