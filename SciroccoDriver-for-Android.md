# SciroccoDriver for Android

SciroccoDriver for Androidは、Android向けのテスト自動化ライブラリの一つです。
[calabash](https://github.com/calabash/calabash-android)と同様のAPIでテストコードを記述することが出来ます。

### 事前準備

* SciroccoDriverでテストをするためには、アプリのInternet permissionを有効にする必要が有ります

~~~
<permission  android:name="android.permission.INTERNET"></permission>
~~~

# API

## General

メソッド |  説明
:--|:--
start_test_server_in_background | テストサーバとアプリを起動します。既にアプリが起動している場合は、再起動します。
start_web_test_server_in_background | テストサーバとWebViewアプリを起動します。既にアプリが起動している場合は、再起動します。
reinstall_apps | テストサーバとアプリを再インストールします。

## Query

メソッド |  説明
:--|:--
query(uiquery, *args) | 条件を指定して、View等の要素を取得します

~~~
query("button index:1")                # => [{"id"=>"save", "enabled"=>true, "contentDescription"=>nil, "class"=>"android.widget.Button", "text"=>"Save", "rect"=>{"center_y"=>724.0, "center_x"=>645.5, "height"=>64, "y"=>692, "width"=>71, "x"=>610}, "description"=>"android.widget.Button{4267b4a0 VFED..C. ........ 497,243-568,307 #7f070023 app:id/save}"}]
query("button index:1").first.keys     # => ["id", "enabled", "contentDescription", "class", "text", "rect", "description"]
query("button", "text")                # => ["Optional Settings", "Save", "Cancel", "Get a free blog at WordPress.com"]
query("button", "text", "length")      # => [17, 4, 6, 32]
query("button", "text", "toLowerCase") # => ["optional settings", "save", "cancel", "get a free blog at wordpress.com"]
~~~

## Touch

メソッド |  説明
:--|:--
touch(uiquery, options={}) | uiqueryで指定された要素をタッチします。同時にスクリーンショットを取得します。
screen_touch(x, y) | 指定された座標をタッチします。同時にスクリーンショットを取得します。
screen_touch_down(x, y) | 指定された座標にtouch_downイベントを送ります。
screen_touch_up(x, y) | 指定された座標にtouch_upイベントを送ります。

~~~
touch("* marked:'Save'")
touch("button index:0")
touch("button")
touch(query("button index:0"))
touch(query("button").first)
touch(query("button"))
screen_touch(100, 200)
~~~

## Drag

メソッド |  説明
:--|:--
screen_drag([[x, y, interval_millisec],[x, y...]...]) | 指定された座標をドラッグします。

## Press

メソッド |  説明
:--|:--
press(key_code) | ハードキーを押下します。:back, :home, :menuが指定可能です。

## Type

メソッド |  説明
:--|:--
type(str) | キーボード入力を行います。

## Screenshot

メソッド |  説明
:--|:--
screenshot | スクリーンショットを取得します。

## WebView

`start_web_test_server_in_background`でWebViewアプリを起動している場合のみ実行可能なメソッドです

メソッド |  説明
:--|:--
open_uri(uri) | 指定されたURIをWebViewで開きます

## Assertions

メソッド |  説明
:--|:--
fail(msg="Error. Check log for details.") | 指定したメッセージでテストを失敗ます。同時にスクリーンショットを取得します。



# サンプルコード

## Native Applicationのテスト

~~~
# Nativeアプリを起動します
start_test_server_in_background

# ボタンをクリックします
touch("* marked:'Save'")
~~~


## Web Applicationのテスト

~~~
# WebViewアプリを起動
start_web_test_server_in_background

# urlを開く
open_uri('https://m.yahoo.co.jp/')
sleep 2

# テキストボックスに"scirocco cloud"と入力
touch("webview css:'*' nodeName:'INPUT'")
type("scirocco cloud")
sleep 2

# 検索ボタンを押下
touch("webview css:'[type=submit]'")
sleep 2

# スクリーンショットを取得
screenshot
~~~


# 参考情報

* [Calabash Ruby API](https://github.com/calabash/calabash-android/blob/master/documentation/ruby_api.md)
