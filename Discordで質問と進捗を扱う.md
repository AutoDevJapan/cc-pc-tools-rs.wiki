設定済みの Discord で、判断を求める質問と、作業状況を知らせる投稿を扱う方法です。新しい質問ごとに独立した投稿を作り、進捗は別のスレッド（話題ごとの返信欄）に記録します。

## 使い始める前に

作業先の Discord サーバーと投稿先を運用担当に確認します。新しい質問や進捗を送る場合は、導入済みの `unattended-runner.exe` と会話用の設定を使います。既存の返信を読む場合は、導入済みの `discord_ask.exe` と Discord 接続設定が必要です。

## 新しい質問を送る

1. 背景、判断してほしいこと、選択肢を UTF-8 のテキストファイルに書きます。元の ToDo 番号と、作業投稿のスレッド ID（スレッドの URL の末尾にある番号）を控えます。
2. 判断の対象と範囲を、下の形式の別ファイルに書きます。JSON は項目名と値を持つ形式です。例の番号と対象は架空の値です。`todo_id` は元の ToDo 番号に、対象・判断の種類・範囲は実際の依頼に置き換えてください。 [判断範囲の書き方](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/docs/owner-decisions.md)
3. Windows の PowerShell で、準備した値とファイルのパスを `conversation ask` に渡します。`--request-id` は依頼を識別する名前で、英数字で始め、英数字・`_`・`-` で80文字以内にします。

```json
{
  "todo_id": 123,
  "resources": [{"kind": "repository", "id": "example-org/example-repo"}],
  "decision": "direction",
  "scope": {"topic": "利用ガイドの説明順"}
}
```

```text
unattended-runner.exe conversation ask --request-id <質問の識別名> --todo-id <元のToDo番号> --origin-thread <元のスレッドID> --body-file "<本文のパス>" --decision-file "<判断範囲のファイルのパス>"
```

`<…>` は実際の値に置き換えます。成功すると結果が1行の JSON で返ります。新しく投稿したときは `thread_id` が質問のスレッドを示します。Discord でその投稿を開き、質問文を確認します。画像も送りたいときは、コマンドに `--attach "画像のパス"` を加え、投稿で画像が開けることも確認してください。

時間切れや `conversation unavailable` が表示されたときは、表示された段階と Discord の投稿先を確認します。一時的な失敗から復旧後に再試行する場合は、同じ `--request-id` と同じ入力で同じコマンドを実行してください。 [オプションと再試行の仕様](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/docs/discord-conversation.md)

## 進捗を別のスレッドに記録する

進捗用の題名と本文のファイルを用意し、PowerShell で次のように実行します。同じ進捗を再試行する場合は同じ識別名を使います。

```text
unattended-runner.exe conversation log --request-id <進捗の識別名> --title "<題名>" --body-file "<本文のパス>"
```

質問に紐づく進捗へ追記するときは、`--thread` に質問送信時の `progress_thread_id` を渡します。ほかの既存スレッドへ追記する場合は、同じボット（Discord への投稿を代行するプログラム）で送信を確認済みの進捗または作業記録のスレッドを選び、その ID を `--thread` に渡します。送信に成功したら、結果の `url` を開き、質問とは別のスレッドに進捗の文が表示されていることを確かめます。通常の進捗は通知なしで送れます。

## 回答が届いたか確認する

```text
unattended-runner.exe conversation replies --request-id <質問の識別名>
```

`replies_verified` は照合できた回答の件数です。`0` なら確認できた回答はありません。`receipt_file` は確認記録のファイルの場所を示します。`delivery` が `inspection_only` の場合、この結果で分かるのは回答を取得できたところまでです。反映されたか判断するときは、`todo.exe list` で元の ToDo の行を確認します。完了済みのタスクは `todo.exe list --all` で探します。回答待ちの表示とメモを読み、同じ回答を担当が受け取った記録も確認してください。

## 既存の質問への返信を読む

既存のメインセッションへの返信を読む場合は、`discord_ask.exe inbox --state-file` に、その利用者の既存の既読位置ファイルを渡します。日時、本文、投稿場所が結果に出ます。次に読む位置も同じファイルに保存されます。`claude-main` のように `inbox` で受け取る設定の宛先は、返信から自動で起動されません。

ほかの宛先も `inbox` で受け取るようにする場合は、運用担当が既存の Discord 設定を編集します。設定は通常 `%USERPROFILE%\.godd\discord-notify.json` にあり、`CC_ASK_CONFIG` を指定している場合は、その変数が指すファイルを使います。

既存の項目を残したまま、次のように `inbox_only_agents` に宛先の名前を並べます。例の `other-main` は実際の宛先名に置き換えてください。名前は完全一致です。

```json
{
  "inbox_only_agents": ["other-main"]
}
```

「答えあり・未反映」は、回答が確認でき、元の作業への反映が済んでいない表示です。「再開失敗」は担当への配送が済んでいない状態です。一時的な通信障害では、最初の失敗から15分以内に既存の毎分処理で再試行します。

接続復旧後も表示が残る場合は、運用担当が対象を確認し、`discord_ask.exe retry-reply --thread` のあとにそのスレッド ID を指定すると、次の定期確認で未送達の回答を再試行できます。回答後に完了した質問や停止済みの質問は対象外です。`inbox` で受け取る設定の宛先には `retry-reply` は使えません。閉じた質問を定期処理だけで開き直すことはありません。「再開先なし」は、返信を渡す元の担当の確認が必要な状態です。

[作業状況の一覧](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/cc-ask/BOARD.md)では、質問と未完了の作業をまとめて確認できます。投稿文を送らずに試す方法は[文章と公開内容を点検する](https://github.com/AutoDevJapan/cc-pc-tools-rs/wiki/%E6%96%87%E7%AB%A0%E3%81%A8%E5%85%AC%E9%96%8B%E5%86%85%E5%AE%B9%E3%82%92%E7%82%B9%E6%A4%9C%E3%81%99%E3%82%8B)にあります。
