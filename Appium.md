### Appium概要

[Appium](http://appium.io)はモバイルアプリ(Android/iOSなどのネイティブ・Web・ハイブリッドアプリ)を対象としたオープンソースのテスト自動化フレームワークです。

複数のプログラミング言語向けにAPIが提供されており、使い慣れた言語でテストコードを記述することができます。

APIは[Selenium WebDriver](http://www.storklab.com/seleniumhq.org/docs/03_webdriver.html)ベースとなっているため、WebDriverの知識を活用することができ、また他のWebDriverベースのライブラリへも比較的容易にコードを移植することが可能です。

----

### SciroccoCloudにおけるサポート状況
前述の通りAppiumでは複数の言語に対応したAPIが提供されていますが、Scirocco Cloudでは、このうちJava向けのAPIをサポートしています。

Scirocco Cloud上で提供しているAppiumは独自にバージョニングされており、それぞれ実行環境などが異なります。

----

## バージョン

- [v1](#appium_v1)
- [v2](#appium_v2)

## <a name="appium_v1">v1</a>
2015年5月までに作成されたテストクラスはすべてこちらになります。
動作環境は以下の通りです。

```
Appiumバージョン: 0.7.2
Javaバージョン: 6
テスティングフレームワーク: JUnit4(4.11)
```

また、注意点として、Android4.4以上ではテストが動作しません。


### リファレンス

[PDFリファレンス](http://www.scirocco-cloud.com/ja/pdf/trying_to_test_appium_driver.pdf)


## <a name="appium_v2">v2</a>
テストクラス作成のダイアログからバージョン2を選択したときに作成されます。
動作環境は以下の通りです。

```
Appiumバージョン: 1.3.0
Javaクライアントバージョン: 2.0.0
Javaバージョン: 7
テスティングフレームワーク: JUnit4(4.11)
```

### リファレンス

[Appium v2 詳細情報](https://github.com/sonixlabs/scirocco-cloud-support/wiki/Appium-v2)

----

## サンプルアプリ

[サンプルアプリ(simplewebtest.apk)](https://github.com/sonixlabs/scirocco-cloud-support/releases/download/v1.2/simplewebtest.apk)
