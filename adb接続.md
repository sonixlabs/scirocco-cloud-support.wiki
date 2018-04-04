**adb接続機能は現在開発中のため、まだご利用になることは出来ません。リリースまでしばらくお待ちください。**

# adb接続機能とは
`scirocco-go`というツールを使うことにより、SciroccoCloud上のAndroid端末にadb接続することが出来ます。

この機能により、SciroccoCloudの端末を使ってアプリの開発や自動テストを行うことが出来ます。

# 動作環境

- Mac OS X
- Windows

## セットアップ

1. `adb`をインストールし、`PATH`を通します。
    * 参考: [ADBコマンド導入の方法](https://qiita.com/hikaru__m/items/15baae425b6fad25da05)
1. [リリースページ](https://github.com/sonixlabs/scirocco-go/releases)から最新の`scirocco-go`をダウンロードし、解凍します。
1. `scirocco-go`を`PATH`の通ったディレクトリに移動します。(例えば`$HOME/bin`ディレクトリを作成して`PATH`を通し、そこに`scirocco-go`を移動します)
1. [APIKeyページ](https://www.scirocco-cloud.com/users/api_key)で、SciroccoCloudのAPIキーを作成します。
1. ターミナルを開き、環境変数`SCIROCCO_APIKEY`に上記2で作成したAPIキーをセットします。

```sh
[Mac, Linuxの場合]
$ export SCIROCCO_APIKEY=<YOUR_APIKEY>

[Windowsの場合]
$ set SCIROCCO_APIKEY=<YOUR_APIKEY>
```

# 使い方

## SciroccoCloudのWebアプリで選択した端末にadb接続する

## CUIで端末を選択し、adb接続する

ターミナルで以下のコマンドを実行し、端末の一覧を取得します。
    
```sh
$ ./scirocco-go devices
device_id	status		model
427		available	Qua phone
```
    
接続したい端末のdevice_idを指定して、端末にadb接続します。
adb接続中はお客様の端末使用時間が消費されますのでご注意ください

```sh
$ ./scirocco-go connect 427
...
connected to localhost:8080
Device connection succeeded!. deviceName is 'localhost:8080'
```

`adb devices`を実行し、先ほどadb接続した端末が表示されることを確認します。

```sh
$ adb devices
List of devices attached
localhost:8080	device
```

利用が終わったら端末とのadb接続を切断します。

```sh
$ ./scirocco-go disconnect
disconnected everything
```