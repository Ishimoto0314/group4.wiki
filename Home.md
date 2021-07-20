Welcome to the group4 wiki!
# githubからslackへ、自動通知を設定する

## できること

issue, prなどの操作があったとき、自動的にslackにメッセージが飛ぶようにする

## 手順、やり方

1. slackとgithubをアプリ連携させる
2. githubコマンドで、サインインして監査対象を登録する

`/github signin`

3. githubコマンドで、対象リポジトリを登録する

`/github subscribe Ishimoto0314/group4`

4. デフォルトだけでなく、全項目を通知させるには、もう一回コマンド

`/github subscribe Ishimoto0314/group4 reviews, comments, branches, commits:*`

## リンク、情報源
-[SlackとGitHubを連携してissueコメントやプルリク通知をチャンネルに流す方法（2020）_Qiita](https://qiita.com/unsoluble_sugar/items/e42ac352400598a24915)