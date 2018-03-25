# 事前準備

以下の手順がうまく実行できなかった場合、[こちら](mailto:coding-camp@google.com)にお知らせください。代わりの実行環境をサーバ上に用意しておきます。

## 必要条件

イベント中に使うマシンで以下のものが使えるようにインストールしておいてください。

- Python 3.6以降
- mecab
- pip
- git
- sqlite3

### OS別インストール手順
- [Windows](Windows用インストール手順)
- [macOS](macOS用インストール手順)
- [Ubuntu](Ubuntu用インストール手順)

## 準備手順

1. [ここ](https://drive.google.com/open?id=1XpKSpJChLDJrO-rw9EpJ_qEmyc9neCtq)からwpsearch.zip（1.5GB, md5:c739ae1fc4f9ac65073fb4c8eb213ffa）をダウンロードします。
2. wpsearch.zipを任意の場所へ展開します。
3. ターミナルを開いて、展開したwpsearchフォルダに移動してください。
```shell-session
$ cd wpsearch
```
4. Python3用のpythonとpipのコマンド名を調べます。以下のコマンドでPython3用になっていることを確認できます。
```shell-session
$ python -V
Python 3.6.4
$ pip -V
pip 9.0.3 from /usr/local/lib/python3.6/site-packages (python 3.6)
```
- 注意：Python3のコマンドがpython3やpython3.6などになっている場合があります
- 注意：Python3用pipがpip3になっている場合があります
5. パッケージをインストールします。
```shell-session
$ pip install -r requirements.txt
```
- 注意：4で確認したpipコマンドを使います
- 注意：sudoが必要な場合もあります
6. test.pyを走らせて動作確認
```shell-session
$ python test.py
natto-py OK
sqlite3 OK
bottle OK
tqdm OK
事前準備チェック成功
```
- 注意：4で確認したpythonコマンドを使います
- チェック成功と出力されれば大丈夫です
