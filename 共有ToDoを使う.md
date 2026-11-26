`todo.exe` は、タスク、進捗、ほかのタスクの完了待ちを記録する Windows 向けのコマンドです。すでに使っているタスクを探す方法と、共有データから独立した練習用の一覧を作る方法を説明します。

## 登録済みのタスクを見る

導入済みの `todo.exe` を実行できる PowerShell で、`todo.exe list` を入力してください。タスク番号、状態、プロジェクト名、タスク名が行ごとに表示されます。完了済みのタスクを含めるには `todo.exe list --all` を使います。特定のプロジェクトに絞るには `todo.exe list "プロジェクト名"` の「プロジェクト名」を、一覧に表示された名前に置き換えます。

共有ToDo Cloud をブラウザーで使う場合は、[ブラウザーで共有ToDoを使う](https://github.com/AutoDevJapan/cc-pc-tools-rs/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E3%81%A7%E5%85%B1%E6%9C%89ToDo%E3%82%92%E4%BD%BF%E3%81%86)を参照してください。

## 練習用のタスクを登録する

[Windows で試す](https://github.com/AutoDevJapan/cc-pc-tools-rs/wiki/Windows%E3%81%A7%E8%A9%A6%E3%81%99)でビルドしたあと、リポジトリのフォルダーを開いた PowerShell で実行します。この PowerShell だけで、毎回新しい練習用フォルダーを保存先に指定します。

```powershell
$demoTodo = Join-Path $env:TEMP ("todo-demo-" + [guid]::NewGuid().ToString("N"))
$demoJobs = Join-Path $demoTodo "jobs"
New-Item -ItemType Directory -Path $demoTodo, $demoJobs | Out-Null
$env:CC_TODO_HOME = $demoTodo
$env:CC_TODO_JOBS = $demoJobs
.\target\debug\todo.exe project Demo $demoTodo
.\target\debug\todo.exe add Demo "案内を読む"
.\target\debug\todo.exe list Demo
```

`added 1` と表示され、続く一覧で番号 `1` と題名「案内を読む」が見えれば登録できています。`CC_TODO_HOME` は一覧の保存先、`CC_TODO_JOBS` は担当の実行記録を探す先です。練習後はこの PowerShell を閉じてください。

## 進捗と完了待ち

実際の一覧では、表示されたタスク番号を使います。たとえば `todo.exe progress 15 40` は、番号15の確認済みの進捗を40%として記録します。`todo.exe wait 15 --on 12` を登録すると、番号15は番号12の完了を待ちます。`todo.exe list` の番号15の行に「ToDo 12 待ち」が表示されれば待機が登録されています。

複数のタスクを待つときは `--on` を繰り返します。待ち先がすべて完了すると、タスクは通常の割り当てを受けられる状態に戻ります。スケジューラーは作業を割り当てるツールです。すでに動いている担当は、待機の登録だけでは終了しません。 [完了待ちの仕様](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/docs/todo-wait.md)

## 保存済みの容量判定を読む

容量判定が導入済みの環境で `todo.exe capacity-status` を実行すると、保存済みの判定を JSON（項目名と値を持つ形式）で表示します。`registered` が `false` なら容量判定のタスクが未登録です。`result` が `null` なら保存済みの結果はありません。

Cloud 同期を使う PC では、対応するサーバーと接続用の `todo-cloud-bridge.exe` が必要です。容量判定の表示は、サーバーの版と PC 側の一時保存が一致した場合に成功します。不一致のエラーが出たら、通常の同期が終わってから読み直してください。 [容量判定の仕様](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/docs/capacity-decision-3085.md)・[更新用リースを使わない版の Windows 配布状況](https://github.com/AutoDevJapan/cc-pc-tools-rs/issues/791)
