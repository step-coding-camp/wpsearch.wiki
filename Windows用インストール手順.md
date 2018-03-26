# Windows用インストール手順

Windows 10を想定した手順です。

1. Windows Subsystem for LinuxでUbuntuをインストールしてください。
  - [公式手順（英語）](https://docs.microsoft.com/ja-jp/windows/wsl/install-win10)
  - [日本語手順 Qiita](https://qiita.com/Brutus/items/f26af71d3cc6f50d1640)

  - &#x26a0; Windows純粋のPythonを使おうとすると、MeCabの配布バイナリが32bitなのが原因で、インストールに苦労します。

2. Python3.6をインストールする。コマンド名はpython3.6になります。
```shell-prompt
$ sudo add-apt-repository ppa:deadsnakes/ppa
$ sudo apt-get update
$ sudo apt-get install python3.6
```
3. pipをインストールする。コマンド名はpipになります。
```shell-prompt
$ curl -s "https://bootstrap.pypa.io/get-pip.py" | sudo python3.6
```
4. gitをインストールする。
```shell-prompt
$ sudo apt-get install git
```
5. sqlite3をインストールする。
```shell-prompt
$ sudo apt-get install sqlite3
```
6. MeCabをインストールする。
```shell-prompt
$ sudo apt-get install mecab libmecab-dev mecab-ipadic-utf8
```
7. NodeJSをインストールする。
```shell-prompt
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
8. 以下のコマンドをコピペした時に文字化けしないことを確認する
```shell-prompt
$ echo あいう
```
文字化けする場合はウィンドウのタイトルバーを右クリックし、プロパティを開きフォントをMSゴシックに変更する。