# dotfiles

macOS（zsh）と WSL Ubuntu（bash）のシェル設定。

## 構成

| パス | 内容 |
|---|---|
| `common/env.sh` | bash / zsh 共通の環境変数 |
| `common/init.sh` | bash / zsh 共通の対話シェル初期化（mise・starship・エイリアス） |
| `common/aliases.sh` | エイリアス |
| `.zsh/` | macOS（zsh）固有の設定。`ZDOTDIR` で読み込む |
| `.bash/` | WSL Ubuntu（bash）固有の設定。`BASHDOTDIR` で読み込む |
| `mise/global.toml` | mise のグローバル設定。`MISE_GLOBAL_CONFIG_FILE` で参照する |
| `starship.toml` | プロンプト設定。`STARSHIP_CONFIG` で参照する |

ツールのバージョンは mise で管理する。各リポジトリの `.node-version` / `.python-version` / `mise.toml` を読み、`package.json` の `packageManager` で固定した yarn / pnpm は corepack 経由で使う。starship や terraform のような、どのリポジトリにも属さないツールは `mise/global.toml` にグローバルに固定する。

mise のグローバル設定は `mise/global.toml` に書く。`mise use -g` もこのファイルを書き換える。`~/.config/mise/config.toml` は置かない。mise は親ディレクトリをたどって `.config/mise/config.toml` も探すので、このファイルは `$HOME` のプロジェクト設定として読まれ、`$HOME` 配下では `mise/global.toml` より優先される。

venv の外の `pip install` は止める。`common/env.sh` で `PIP_REQUIRE_VIRTUALENV=true` にしているので、venv の外で `pip install` すると `ERROR: Could not find an activated virtualenv (required).` で止まる。`uninstall` や `download` など、`list`・`show` のような調べるだけのもの以外のサブコマンドも同じように止まる。mise が `.python-version` を読んで入れる Python には PEP 668 の `EXTERNALLY-MANAGED` が無く、止めないと、同じ版を使う全プロジェクトで共有する site-packages に入るため。venv の Python（`<venv>/bin/python -m pip`）からは、activate していなくても止まらない。止めずに実行したい手順では、`PIP_REQUIRE_VIRTUALENV=false pip install ...` のように付けて実行する。

## セットアップ

```shell
git clone https://github.com/fumimi23/dotfiles.git ~/dotfiles
```

### 1. シェルから読み込ませる（OS ごとの差分）

#### macOS（zsh）

`$HOME/.zshenv` に追記する。

```shell
# My dotfiles
if [ -d "$HOME/dotfiles/.zsh" ] ; then
    export ZDOTDIR=$HOME/dotfiles/.zsh
    source $ZDOTDIR/.zshenv
fi
```

GNU grep と zsh 補完だけは mise ではなく Homebrew で入れる。

```shell
brew install grep zsh-completions
```

#### WSL Ubuntu（bash）

`$HOME/.bashrc` に追記する。

```shell
# My dotfiles
if [ -d "$HOME/dotfiles/.bash" ] ; then
    export BASHDOTDIR=$HOME/dotfiles/.bash
    source $BASHDOTDIR/.bashrc
fi
```

### 2. mise とツールを入れる（共通）

```shell
curl https://mise.run | sh
exec $SHELL -l
mise install
exec $SHELL -l
```

mise は Homebrew や apt ではなく公式インストーラで入れる。パッケージマネージャ経由で入れると `mise self-update` が無効化されるため。

`mise/global.toml` の版を変えたら、各マシンで `mise install` し直す。

### 3. リポジトリごとの初回作業

```shell
cd <リポジトリ>
mise trust
mise install
```
