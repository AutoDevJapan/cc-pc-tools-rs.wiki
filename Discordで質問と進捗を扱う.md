設定済みの Discord で、判断を求める質問と、作業状況を知らせる投稿を扱う方法です。新しい質問ごとに独立した投稿を作り、進捗は別のスレッド（話題ごとの返信欄）に記録します。

## 使い始める前に

作業先の Discord サーバーと、質問・進捗の投稿先を運用担当に確認します。新しい会話の受付には、導入済みの `unattended-runner.exe` と会話用の設定を使います。既存の投稿を読む場合は、導入済みの `discord_ask.exe` と Discord 接続設定が必要です。

## 新しい質問を用意して、送信結果を確かめる

1. UTF-8 のテキストファイルに背景、判断してほしいこと、選択肢を書きます。元の ToDo 番号と作業投稿のスレッド ID（スレッドの URL の末尾にある番号）を確認します。判断の対象と範囲は、JSON（項目名と値を持つ形式）の別ファイルに書きます。ファイルの形式は[新しい質問・回答の手順](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/docs/discord-conversation.md)にあります。
2. Windows の PowerShell で、準備したファイルのパスと番号を下の例の各項目に渡します。`--request-id` は同じ依頼を見分ける番号です。
3. Discord で質問の投稿を開き、質問文や添付した画像が読めることを確認します。進捗は `conversation log` で送ります。質問とは別のスレッドに投稿があることを確認してください。

```text
unattended-runner.exe conversation ask --request-id <依頼番号> --todo-id <元のToDo番号> --origin-thread <元のスレッドID> --body-file <本文のパス> --decision-file <判断範囲のファイルのパス>
```

`<…>` は実際の値に置き換え、空白を含むファイルのパスは二重引用符で囲みます。時間切れで送れたか不明なときは、同じ依頼番号と入力で送信記録を照合してください。

新しい質問の回答状況は `unattended-runner.exe conversation replies --request-id` のあとに、送信時の依頼番号を渡して確認します。回答が確認できたあと、元の ToDo と担当に内容が反映されたことを確かめます。

## 既存の質問への返信を読む

既存のメインセッションへの返信を読む場合は、`discord_ask.exe inbox --state-file` に、その利用者の既存の既読位置ファイルを渡します。結果に投稿の日時、本文、場所が出ます。次に読む位置を同じファイルに保存するため、別の担当のファイルと取り違えないでください。`claude-main` のように `inbox` だけで読むよう設定された宛先では、返信から担当が自動起動されません。

「再開失敗」が出たら、担当への回答配送が済んでいません。接続復旧後も表示が残る場合は、運用担当が対象スレッドを確認し、`discord_ask.exe retry-reply --thread` のあとにそのスレッドの数字の ID を渡すと、定期確認でこの1件を再試行できます。「再開先なし」の場合は、返信を渡す元の担当を照合してください。

[作業状況の一覧](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/cc-ask/BOARD.md)では、質問のリンクと未完了の作業をまとめて確認できます。投稿文だけを試すには [文章と公開内容を点検する](https://github.com/AutoDevJapan/cc-pc-tools-rs/wiki/%E6%96%87%E7%AB%A0%E3%81%A8%E5%85%AC%E9%96%8B%E5%86%85%E5%AE%B9%E3%82%92%E7%82%B9%E6%A4%9C%E3%81%99%E3%82%8B) を参照してください。
