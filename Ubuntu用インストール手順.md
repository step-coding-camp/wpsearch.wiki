# Ubuntu用インストール手順

1. Python3, pipをインストールする。
  - 16.04の場合：以下のコマンドを実行する。コマンド名はpython3.6とpipになります。
```shell-prompt
$ sudo add-apt-repository ppa:deadsnakes/ppa
$ sudo apt-get update
$ sudo apt-get install python3.6
$ curl -s "https://bootstrap.pypa.io/get-pip.py" | sudo python3.6
```
  - 17.10以降の場合：Python3はデフォルトでインストールされています。以下のコマンドを実行する。コマンド名はpython3とpip3になります。
```shell-prompt
$ sudo apt-get update
$ sudo apt-get install python3-pip
```
4. gitをインストールする。
```shell-prompt
$ sudo apt-get install git
```
5. sqlite3をインストールする。
```shell-prompt
$ sudo apt-get install sqlite3
```
5. MeCabをインストールする。
```shell-prompt
$ sudo apt-get install mecab libmecab-dev mecab-ipadic-utf8
```
6. NodeJSをインストールする。
```shell-prompt
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```