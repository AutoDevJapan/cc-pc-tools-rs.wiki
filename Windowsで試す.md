Windows で、共有ToDo のコマンドをソースから作り、練習用のフォルダーで動かす手順です。すでに運用中の環境がある場合は、そこで指定された配布版を使ってください。

## 用意するもの

- 64ビットの Windows（x64）と PowerShell。PowerShell はコマンドを入力する画面です。
- [Git for Windows](https://git-scm.com/install/windows) と [rustup](https://rustup.rs/)。Git はソースを取得するツールで、rustup は Rust を導入・更新するツールです。
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/) の「C++ によるデスクトップ開発」。C++ コンパイラーと Windows SDK が含まれる構成を使います。 [Windows 用 Rust の要件](https://doc.rust-lang.org/rustc/platform-support/windows-msvc.html#requirements)
- ソースと依存ライブラリを取得できるネットワーク。以下では、このリポジトリの [Windows CI](https://github.com/AutoDevJapan/cc-pc-tools-rs/blob/main/.github/workflows/build-speed.yml) が使う Rust 1.95.0 を指定します。

## ビルドしてヘルプを表示する

スタートメニューから PowerShell を開きます。`Set-Location` のあとにソースを置きたいフォルダーのパスを引用符で囲んで入力し、移動してください。`git --version` と `rustup --version` でバージョンが表示されたら、以下を上から順に実行します。途中でエラーが出たら、その行を解決してから続けます。

```powershell
git clone https://github.com/AutoDevJapan/cc-pc-tools-rs.git
Set-Location cc-pc-tools-rs
rustup toolchain install 1.95.0-x86_64-pc-windows-msvc --profile minimal
cargo +1.95.0-x86_64-pc-windows-msvc build --locked -p cc-todo --bin todo --target-dir .\target
.\target\debug\todo.exe --help
```

`cargo` は Rust のビルドツールです。`--locked` はリポジトリに記録された依存ライブラリの版を使う指定です。初回は依存ライブラリのダウンロードとビルドで時間がかかります。Cargo の最後に `Finished` と出て、続くヘルプで `Usage: todo.exe <COMMAND>` と `list` や `add` が表示されれば、実行ファイルを起動できています。

`link.exe` が見つからない場合は C++ ビルドツールと Windows SDK の有無を確認し、Visual Studio の Developer PowerShell を開いてビルドからやり直します。

## 次に試す

[共有ToDoを使う](https://github.com/AutoDevJapan/cc-pc-tools-rs/wiki/%E5%85%B1%E6%9C%89ToDo%E3%82%92%E4%BD%BF%E3%81%86)の練習手順では、ビルドした `todo.exe` を使います。Discord の確認やジョブの起動に進む場合は、それぞれの実行ファイルと導入済みの設定を [ツールと技術資料](https://github.com/AutoDevJapan/cc-pc-tools-rs/wiki/%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A8%E6%8A%80%E8%A1%93%E8%B3%87%E6%96%99) で確認してください。
