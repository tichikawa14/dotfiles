[![Installation and Setup Check](https://github.com/tichikawa14/dotfiles/actions/workflows/setup.yaml/badge.svg)](https://github.com/tichikawa14/dotfiles/actions/workflows/setup.yaml)
[![Shellcheck](https://github.com/tichikawa14/dotfiles/actions/workflows/shellcheck.yaml/badge.svg)](https://github.com/tichikawa14/dotfiles/actions/workflows/shellcheck.yaml)

# dotfiles for Apple Silicon MacBook

macOS用の個人設定です。[mise](https://mise.jdx.dev/)でパッケージ、GUIアプリ、dotfiles、macOS設定を管理します。

## 初回セットアップ

```sh
xcode-select --install
git clone https://github.com/tichikawa14/dotfiles.git ~/dotfiles
~/dotfiles/scripts/initialize.sh
```

Homebrewとmiseを導入し、`mise bootstrap`で環境を構築します。途中でApp Storeへのログインやsudoパスワードが必要になる場合があります。

## 日常運用

dotfilesは`~/dotfiles`へのsymlinkなので、普段どおりホーム側を編集してコミットします。

```sh
vim ~/.zshrc
git -C ~/dotfiles diff
git -C ~/dotfiles add .
git -C ~/dotfiles commit -m "zsh設定を更新"
git -C ~/dotfiles push
```

パッケージやmacOS設定を変更したときは、planを確認してから再適用します。

```sh
mise -C ~/dotfiles bootstrap plan
mise -C ~/dotfiles bootstrap
mise -C ~/dotfiles bootstrap status
```

日常利用する開発ツールはグローバルmise設定で管理し、プロジェクト固有のバージョンが必要な場合は各プロジェクトで上書きします。

## パッケージの変更

CLIツールとApp Storeアプリはmiseで追加します。

```sh
mise -C ~/dotfiles bootstrap packages use brew:jq
mise -C ~/dotfiles bootstrap packages use mas:497799835
```

Homebrew caskは`scripts/install-casks.sh`を編集して適用します。

```sh
vim ~/dotfiles/scripts/install-casks.sh
mise -C ~/dotfiles run casks
```

削除時は宣言を消すだけではアンインストールされません。`brew uninstall`、`brew uninstall --cask`、`mas uninstall`で対象を個別に削除します。

## その他手動で行う設定

`mise bootstrap`では管理しないため、新しいMacのセットアップ時に以下を確認します。

### RunCat NeoのClaude Code利用率

Anthropicのusage APIから5時間枠・7日枠の利用率と、日本時間のリセット日時を5分ごとに反映します。
認証にはKeychainにあるClaude CodeのOAuthトークンを使うため、Claude Codeへのログインが必要です。
トークンの期限が切れている間は取得を見送り、Claude Codeを使ってトークンが更新されると再開します。

```sh
mise -C ~/dotfiles run runcat-claude
```

RunCat Neoの「設定 → Metrics → Custom Metrics」で `~/.claude/runcat-usage.json` を追加します。
エラーは `~/.claude/runcat-usage-error.log` に出力されます。

解除する場合は以下を実行します。

```sh
launchctl bootout "gui/$(id -u)/local.runcat.claude-usage"
rm ~/Library/LaunchAgents/local.runcat.claude-usage.plist
```

### RunCat NeoのCodex利用率

ChatGPTのusage APIから5時間枠・7日枠の利用率と、日本時間のリセット日時を5分ごとに反映します。
認証には `~/.codex/auth.json` のトークンを使うため、Codexへのログインが必要です。

```sh
mise -C ~/dotfiles run runcat-codex
```

RunCat Neoの「設定 → Metrics → Custom Metrics」で `~/.codex/runcat-usage.json` を追加します。
エラーは `~/.codex/runcat-usage-error.log` に出力されます。
利用率データや認証情報はGit管理しません。各Macで上のコマンドとRunCatへの登録を行ってください。

解除する場合は以下を実行します。

```sh
launchctl bootout "gui/$(id -u)/local.runcat.codex-usage"
rm ~/Library/LaunchAgents/local.runcat.codex-usage.plist
```

### Xcode

- [ ] Xcodeのライセンスに同意する

### `.zsh_history`移行

- [ ] 旧Macの `~/.zsh_history` をMacのファイル共有で新Macのホームフォルダにコピーし、既存のファイルを置き換える

### システム環境設定

- [ ] システム設定 > ディスプレイ > 解像度を適宜変更する
- [ ] システム設定 > 通知 > 必要なアプリの通知をオンにする
- [ ] システム設定 > デスクトップとDock > デフォルトのWebブラウザをArcにする
- [ ] システム設定 > ディスプレイ > 複数のディスプレイを配置する
- [ ] システム設定 > 壁紙・スクリーンセーバーを適宜変更する
- [ ] システム設定 > ロック画面 > ディスプレイをオフにする時間を適宜変更する
- [ ] システム設定 > ユーザーとグループ > ユーザーアイコンを変更する
- [ ] システム設定 > キーボード > キーボードショートカット > Spotlight > Spotlight検索を表示をオフにする
- [ ] システム設定 > 一般 > ソフトウェアアップデート > 自動アップデートをオフにする
- [ ] `~/Downloads/スクリーンショット`を作成し、`Shift+Command+5` > オプション > 保存先に指定する

### 毎朝のスリープ解除と日中のスリープ防止

- [ ] macOSで毎朝5時にスリープを解除する。既存の繰り返し予約は上書きされるため、実行前に `pmset -g sched` で確認する。

  ```sh
  sudo pmset repeat wake MTWRFSU 05:00:00
  pmset -g sched
  ```

- [ ] 出力に `wake at 5:00AM every day` があることを確認する。
- [ ] Amphetamineの「一般」で「ログイン時にAmphetamineを起動」をオンにする。
- [ ] 「トリガー」で全曜日の5:00〜23:00をスケジュールに設定し、「ディスプレイのスリープを許可」にチェックを入れる。トリガー機能と作成したトリガーの両方をオンにする。
- [ ] 蓋を閉じたまま使う場合は、トリガーの「ディスプレイを閉じたとき、システムのスリープを許可」をオフにする。
- [ ] Apple Silicon Macで蓋を閉じたまま電源を抜き差しする場合は、Amphetamineの案内に従ってPower Protectを導入する。導入すると、管理者グループのユーザーは以下の2コマンドをパスワードなしで実行できる。
- [ ] 次のコマンドで両方の権限を確認する。`sudo -ll` は権限を表示するだけで、スリープ設定は変更しない。

  ```sh
  sudo -ll /usr/bin/pmset -a disablesleep 1
  sudo -ll /usr/bin/pmset -a disablesleep 0
  ```

  両方に `amphetamine_PowerProtect` と `!authenticate` が表示されることを確認する。

- [ ] トリガーの時間内に蓋を閉じて電源を抜き差しし、蓋を開けてから次のコマンドでテスト中のスリープ記録がないか確認する。

  ```sh
  pmset -g log | grep 'Entering Sleep' | tail -10
  ```

### Finder

- [ ] よく使う項目にホームディレクトリなどを追加する

### CleanShot X

- [ ] Capture Areaを`Shift+Command+4`にする
- [ ] Capture Fullscreenを`Shift+Command+5`にする
- [ ] All-In-Oneを`Control+Shift+Command+4`にする
- [ ] Scrolling Captureを`Shift+Command+2`にする
- [ ] Screen Recordingを`Shift+Command+3`にする
- [ ] Text Recognitionを`Control+Shift+Command+T`にする

### Raycast

- [ ] Export Settings & Dataで`.rayconfig`をGit管理外の安全な場所へ書き出す
- [ ] 新しいMacでImport Settings & Dataから`.rayconfig`を読み込む
- [ ] カレンダー連携を設定する

### DockDoor

- [ ] 除外アプリにLINEとSparkを追加する
- [ ] Window Switcherを現在のモニターとSpaceのウインドウだけ表示する設定にする
- [ ] メニューバーアイコンを非表示にする

### Nani

- [ ] 選択したテキストを翻訳するショートカットを`Option+Command+J`にする

### GitHub

- [ ] SSH秘密鍵・公開鍵を登録する
- [ ] `gh auth login`でログインする

### AWS

- [ ] `aws configure`で認証情報を設定する
