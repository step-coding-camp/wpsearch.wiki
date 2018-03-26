# macOS用インストール手順

macOS High Sierraで[HomeBrew](https://brew.sh/#install)がインストールしてある前提での手順です。

sqlite3はデフォルトでインストールされています。

1. Python 3をHomeBrewでインストールする。コマンド名はpythonになります。
```shell-session
$ brew install python
```
  - OSにデフォルトでインストールされているのはPython 2.7です。
  - &#x26a0; この方法で実行するとデフォルトのpythonがPython3になってしまいます。
2. MeCabと辞書をインストールする。
```shell-session
$ brew install mecab mecab-ipadic
```
3. gitはXcode Commandline Toolsの一部としてインストールされている可能性があります。まず、すでにインストールされているか確認してください。
```shell-session
$ git --version
```
gitがインストールされていなかった場合は、以下のコマンドでインストールします。
```shell-session
$ brew install git
```
4. NodeJSをインストールするために、[ここ](https://nodejs.org/dist/v8.10.0/node-v8.10.0.pkg)からNodeJSのインストーラーをダウンロードして実行する。