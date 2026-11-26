作業のために開いた Chrome のタブを、作業番号と作成記録で特定する方法です。導入済みの `owner_chrome.exe` と、対象の Chrome に接続できる環境を使います。

## 閉じるタブを特定する

1. 作業の実行記録から、ジョブ ID（作業を特定する番号または文字列）と、対象タブの記録 ID を控えます。ジョブの保存フォルダー内にある `chrome-tabs` を開きます。緊急時に作った記録は `chrome-emergency-tabs` にあります。対象のファイル名から `.json` を除いた文字列が記録 ID です。
2. Windows の PowerShell で `owner_chrome.exe inventory` を実行します。接続できる Chrome の一覧が JSON（項目名と値を持つ形式）で出ます。作成記録の `instance`（拡張機能の識別子）と `generation`（接続の世代）に一致する行を探し、その行の `tabs` に記録の `tab` と同じタブ番号があることを確かめます。
3. 片付ける対象を確認できたら、`owner_chrome.exe close` のあとに、ジョブ ID、記録 ID、作業が終わった理由をこの順に指定します。理由が複数の単語からなる場合は引用符で囲みます。
4. 結果が `closed: 1`（閉じた）か `gone: 1`（すでに閉じている）かを確認します。閉じられなかったときは、対象の記録を残して既存の巡回処理で再確認します。

残すよう指定されたタブは `keep` で記録できます。作成記録と照合できないタブや、今後使うタブはそのままにします。 [Chrome のタブの後片付け](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/cc-chrome/README.md)
