### とりあえず始めるための基本コマンド、用語
Git & TortoiseGitを使う基本コマンド<br>
https://qiita.com/yasushi00/items/74ebfa18545a27cf78d2<br>

#### commit & push取り消し①<br>
消したいcommitに対して、打ち消すcommitを作成する⇒履歴が残るためこちらを推奨<br>
git revert `ID` <br>
git push<br>
https://gist.github.com/satoshin2071/4b9a66e0a7ec18a6fa21<br>

#### commit & push取り消し②<br>
commit履歴を消せる、リモートレポジトリも強制的に上書きしてPushできる⇒わかりやすい反面、履歴が消えるため、使用時は注意が必要<br>
git reset --hard `ID` <br>
git push origin +`branch name` <br>
https://awesome-linus.com/2019/03/09/git-push-by-mistake/<br>

#### merge時にコンフリクトした際の対処法<br>
https://futureys.tokyo/lets-resolve-conflict-on-git/

#### merge、Pullrequest手順<br>
https://qiita.com/samurai_runner/items/7442521bce2d6ac9330b<br>