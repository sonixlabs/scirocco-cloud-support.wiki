### Appium概要

[Appium](http://appium.io)はモバイルアプリ(Android/iOSなどのネイティブ・Web・ハイブリッドアプリ)を対象としたオープンソースのテスト自動化フレームワークです。

複数のプログラミング言語向けにAPIが提供されており、使い慣れた言語でテストコードを記述することができます。

APIは[Selenium WebDriver](http://www.storklab.com/seleniumhq.org/docs/03_webdriver.html)ベースとなっているため、WebDriverの知識を活用することができ、また他のWebDriverベースのライブラリへも比較的容易にコードを移植することが可能です。

----

### SciroccoCloudにおけるサポート状況
前述の通りAppiumでは複数の言語に対応したAPIが提供されていますが、Scirocco Cloudでは、このうちJava向けのAPIをサポートしています。

----

<!--
Scirocco Cloud上で提供しているAppiumは独自にバージョニングされており、それぞれ実行環境などが異なります。

### バージョン
----
#### ■バージョン1
2015年5月までに作成されたテストクラスはすべてこちらになります。
-->
### 動作環境

```
Appiumバージョン: 0.7.2
Javaバージョン: 6
テスティングフレームワーク: JUnit4(4.11)
```

また、注意点として、Android4.4以上ではテストが動作しません。

----

### リファレンス

[PDFリファレンス](http://www.scirocco-cloud.com/ja/pdf/trying_to_test_appium_driver.pdf)

<!--
#### ■バージョン2
テストクラス作成のダイアログからバージョン2を選択したときに作成されます。
動作環境は以下の通りです。

```
Appiumバージョン: 1.3.0
Javaバージョン: 7
テスティングフレームワーク: JUnit4(4.11)
```
-->

----

### サンプルアプリ
[simplewebtest](https://github.com/sonixlabs/scirocco-cloud-support/releases/download/v1.1/simplewebtest.apk)

<!-- -->

----

# <a name="examples">サンプルコード</a>

## テストライブラリを指定してテストをAppiumを起動する

Appiumでは２つのモード（テストライブラリ）を利用することができます。  
それぞれのモードでは動作端末や利用できるクラス・メソッドなどに差異があります。  
詳細は公式のドキュメントをご参照ください。

以下ではモードを指定してテストを実行し、アプリが起動したところでスクリーンショットを取得するサンプルを示します。

### Appiumモード（Android4.2以上でのみ動作）

```java
public class AppiumSample extends ScAppiumBaseTestCase {
  @Before
  public void setUp() throws Exception {
    // Appiumモードを利用するように設定
    setAutomation(Automation.APPIUM);

    // ScAppiumBaseTestCaseのセットアップメソッド呼び出し（必須）
    super.setUp();
  }

  @Test
  public void testAppium() throws Exception {
    // アプリが立ち上がったところでスクリーンショットを撮る
    takeScreenshot();
  }
}
```

※ Appium/Selendroidモード共通で、@Beforeではメソッド末尾でsuper.setUp()をコールする必要があります。

### Selendroidモード（Android2.2以上で動作）

Selendroidモードのセットアップコードでは、Appiumと異なりテスト対象アプリのパッケージとActivityの設定が必要です。

```java
public class AppiumSample extends ScAppiumBaseTestCase {
  @Before
  public void setUp() throws Exception {
    // Selendroidモードを利用するように設定
    setAutomation(Automation.SELENDROID);
    // テスト対象アプリのパッケージと起動するActivityの設定
    setAppPackage("com.example.simplewebtest");
    setAppActivity("MainActivity");

    // ScAppiumBaseTestCaseのセットアップメソッド呼び出し（必須）
    super.setUp();
  }

  @Test
  public void testAppium() throws Exception {
    // アプリが立ち上がったところでスクリーンショットを撮る
    takeScreenshot();
  }
}
```

## <a name="page_page_object_pattern">Page Object Pattern</a>
Page Object Patternとは、UI変更に強いテストコードを書くためのパターンです。  
各画面を表すPage Objectに詳細を隠蔽し、テストクラスからはPage Objectに対して宣言的に命令を発行するようにします。

### MainPage
ボタンに対するLocatorをメンバとして持たせ、jumpアクションが要求された際に要素の実体を取得、クリックするようにしています。

また、jumpによってWebPageに遷移するため、WebPageを生成して返しています。

```java
class MainPage extends PageObject {
  By jumpButtonLocator = By.name("jump!");

  public MainPage(WebDriver driver) {
    super(driver);
  }

  public WebPage jump() {
    driver.findElement(jumpButtonLocator).click();
    sleep(3000);
    return new WebPage(driver);
  }
}
```

### WebPage
```java
class WebPage extends PageObject {
  public WebPage(WebDriver driver) {
    super(driver);
  }

  public MainPage back() {
    driver.navigate().back();
    sleep(3000);
    return new MainPage(driver);
  }
}
```

### SampleTest

テストケース本体では各画面を表すPageObjectに対してアクションを指定します。  
ページとテストケースの結合が疎になり、テストの流れが分かりやすくなります。

```java
public class SampleTest extends ScAppiumBaseTestCase {
  @Before
  public void setUp() throws Exception {
    setAutomation(Automation.APPIUM);
    super.setUp();
  }

  @Test
  public void sample1() throws Exception {
    printTraceLog("Start sample1");

    MainPage main = new MainPage(driver);
    takeScreenshot();

    WebPage web = main.jump();
    takeScreenshot();

    main = web.back();
    takeScreenshot();

    printTraceLog("End sample1");
  }
}
```

----


# <a name="page_class_reference">Class Reference</a>

## Classes
- [ScAppiumBaseTestCase](#ScAppiumBaseTestCase)
- [PageObject](#PageObject)

## Enum Classes
- [Automation](#Automation)

----

## <a name="ScAppiumBaseTestCase"> ScAppiumBaseTestCase </a>
Appiumのテストコードを記述する際に継承するクラスです。

- [takeScreenshot()](#takeScreenshot_)
- [takeScreenshot(String fileName)](#takeScreenshot_fileName)
- [printTraceLog(Object obj)](#printTraceLog_obj)
- [getTestMethodName()](#getTestMethodName_)
- [getAutomation()](#getAutomation_)
- [setAutomation(Automation automation)](#setAutomation_automation)
- [setAppPackage(String packageName)](#setAppPackage_packageName)
- [setAppActivity(String activityName)](#setAppActivity_activityName)
- [setAppWaitPackage(String packageName)](#setAppWaitPackage_packageName)
- [setAppWaitActivity(String activityName)](#setAppWaitActivity_activityName)
- [changeWifiEnabled(boolean enable)](#changeWifiEnabled_enable)
- [changeAirPlaneModeEnabled(boolean enable)](#changeAirPlaneModeEnabled_enable)
- [changeBluetoothEnabled(boolean enable)](#changeBluetoothEnabled_enable)
- [changeSilentModeEnabled(boolean enable)](#changeSilentModeEnabled_enable)
- [changeLocale(String locale)](#changeLocale_locale)
- [changeMockLocation(double latitude, double longitude)](#changeMockLocation_latitude_longitude)
- [changeOrientation(ScreenOrientation orientation)](#changeOrientation_orientation)
- [getWebViewContextHandles()](#getWebViewContextHandles_)
- [nativeApp()](#nativeApp_)
- [webview()](#webview_)
- [webview(int position)](#webview_position)
- [installTestContent(String fileName)](#installTestContent_fileName)
- [setUp()](#setUp_)
- [tearDown()](#tearDown_)

### <a name="takeScreenshot_">String takeScreenshot() </a>
```
スクリーンショットを取得し、dddd_testMethodName形式のファイル名で保存します。
戻り値はファイル名(拡張子含む)です。

ddddは0000～9999までの連番になります。
```

```java
@Test
public void testA() throws Exception {
  takeScreenshot(); // "0001_testA.jpg"
}
```

### <a name="takeScreenshot_fileName">String takeScreenshot(String fileName) </a>
```
スクリーンショットを取得し、fileNameというファイル名で保存します。
戻り値はファイル名(拡張子含む)です。

半角英数、"_"、"-"を除くすべての文字は"_"に置換されます。

fileNameが空/nullの場合、ファイル名はdddd_untitledになります。
ddddは0000～9999までの連番になります。
```

```java
takeScreenshot("Hello_World"); // "Hello_World.jpg"
takeScreenshot("screenshotその１"); // "screenshot___.jpg"
takeScreenshot(""); // "0001_untitled.jpg"
```

### <a name="printTraceLog_obj">void printTraceLog(Object obj) </a>
```
ログを出力します。
出力されたログはレポート画面から確認することができます。
```

```java
printTraceLog("log1");
```

### <a name="getTestMethodName_">String getTestMethodName() </a>
```
実行中のテストメソッド名を取得します。
```

```java
@Test
public void sample() throws Exception {
  getTestMethodName(); // "sample"
}
```

### <a name="getAutomation_">Automation getAutomation() </a>
```
現在設定されているAutomationインスタンスを取得します。
```

```java
Automation automation = getAutomation();
```

### <a name="setAutomation_automation">void setAutomation(Automation automation)</a>
```
Automationを設定します。
```

```java
setAutomation(Automation.APPIUM);
```

### <a name="setAppPackage_packageName">void setAppPackage(String packageName) </a>
```
起動するアプリのパッケージ名を設定します。
Selendroidモードを利用する際は必須となります。
```

```java
setAppPackage("com.example.simplewebtest");
```

### <a name="setAppActivity_activityName">void setAppActivity(String activityName) </a>
```
起動するアプリのActivity名を設定します。
Selendroidモードを利用する際は必須となります。
```

```java
setAppActivity("MainActivity");
```

### <a name="setAppWaitPackage_packageName">void setAppWaitPackage(String packageName) </a>
```
待機するアプリのパッケージ名を設定します。
```

### <a name="setAppWaitActivity_activityName">void setAppWaitActivity(String activityName)</a>
```
待機するアプリのアクティビティ名を設定します。
```

### <a name="changeWifiEnabled_enable">void changeWifiEnabled(boolean enable) </a>
```
Wi-Fiを有効化/無効化します。
```

```java
chageWifiEnabled(false);
```

### <a name="changeAirPlaneModeEnabled_enable">void changeAirPlaneModeEnabled(boolean enable) </a>
```
機内モードを有効化/無効化します。
```

```java
changeAirPlaneModeEnabled(true);
```

### <a name="changeBluetoothEnabled_enable">void changeBluetoothEnabled(boolean enable) </a>
```
Bluetoothを有効化/無効化します。
```

```java
changeBluetoothEnabled(false);
```

### <a name="changeSilentModeEnabled_enable">void changeSilentModeEnabled(boolean enable) </a>
```
サイレントモードを有効化/無効化します。
```

```java
changeSilentModeEnabled(true);
```

### <a name="changeLocale_locale">void changeLocale(String locale) </a>
```
言語・地域設定を変更します。
```

```java
changeLocale("en_US");
```

### <a name="changeMockLocation_latitude_longitude">void changeMockLocation(double latitude, double longitude) </a>
```
擬似ロケーションのGPS座標を変更します。
```

```java
changeMockLocation(35.681382, 139.766084);
```

### <a name="changeOrientation_orientation">void changeOrientation(ScreenOrientation orientation) </a>
```
端末のディスプレイ方向を変更します。
```

```java
changeOrientation(ScreenOrientation.LANDSCAPE);
```

### <a name="getWebViewContextHandles_">Set&lt;String&gt; getWebViewContextHandles() </a>
```
WebViewコンテキストの一覧を取得します。
```

```java
Set<String> handles = getWebViewContextHandles();
```

### <a name="nativeApp_">WebDriver nativeApp() </a>
```
ネイティブアプリのコンテキストに切り替えます。
要素の探索対象がネイティブのViewになります。
```

```java
nativeApp();
```

### <a name="webview_">WebDriver webview() </a>
```
WebViewコンテキストに切り替えます。
要素の探索対象がWebViewになります。

対象が複数の場合、その１つ目が選択されます。
```

```java
webview();
```

### <a name="webview_position">WebDriver webview(int position) </a>
```
position番目のWebViewコンテキストに切り替えます。
要素の探索対象がWebViewになります。

positionの最小値は0です。
```

```java
webview(1);
```

### <a name="installTestContent_fileName">String installTestContent(String fileName) </a>
```
Scirocco Cloud上にTestContentsとして登録したファイルを実機にコピーします。
戻り値は処理の成否とファイル名の文字列表現です。
```

```java
String result = installTestContent("test_picture.jpg"); // ["SUCCESS", "test_picture.jpg"]
```

### <a name="setUp_">void setUp() </a>
```
テストケースのセットアップ処理を行います。

@Beforeアノテーション付きのメソッドを独自に定義した場合、明示的にコールする必要があります。
```

```java
@Before
public void setUp() throws Exception {
  super.setUp();
}
```

### <a name="tearDown_">void tearDown() </a>
```
テストケースの終了処理を行います。

@Afterアノテーション付きのメソッドを独自に定義した場合、明示的にコールする必要があります。
```

```java
@After
public void tearDown() throws Exception {
  super.tearDown();
}
```

----

## <a name="PageObject"> PageObject </a>
Page Object Patternでコードを記述する際に継承するクラスです。

- [screenshot()](#po_screenshot_)
- [screenshot(String fileName)](#po_screenshot_fileName)
- [trace(Object obj)](#po_trace_obj)
- [sleep(long millisecs)](#po_sleep_millisecs)
- [context(String contextHandle)](#po_context_contextHandle)
- [nativeView()](#po_nativeView_)
- [webView()](#po_webView_)
- [swipe(int startx, int starty, int endx, int endy, int duration)](#po_swipe_startx_starty_endx_endy_duration)
- [sendKeyEvent(int key)](#po_sendKeyEvent_key)
- [initElements()](#po_initElements_)
- [initAppiumElements()](#po_initAppiumElements_)

### <a name="po_screenshot_">PageObject screenshot() </a>
```
スクリーンショットを取得し、thisを返します。

ファイルの命名についてはScAppiumBaseTestCase#takeScreenshot()と等しく、連番は共有されます。
```

```java
@Test
public void test() throws Exception {
  takeScreenshot(); // 0001_test.jpg
  new PageObject(driver).screenshot(); // 0002_test.jpg
  takeScreenshot(); // 0003_test.jpg
}
```

### <a name="po_screenshot_fileName">PageObject screenshot(String fileName) </a>
```
スクリーンショットを取得してfileNameという名前で保存し、thisを返します。

ファイルの命名についてはScAppiumBaseTestCase#takeScreenshot(String fileName)に従います。
```

```java
pageObject.screenshot("ss1"); // ss1.jpg
```

### <a name="po_trace_obj">PageObject trace(Object obj) </a>
```
ScAppiumBaseTestCase#printTraceLog(Object obj)と同じ動作をします。

このとき、ログ出力は１つに統合されます。

出力後、thisを返します。
```

```java
pageObject.trace("test"); // test
```

### <a name="po_sleep_millisecs">PageObject sleep(long millisecs) </a>
```
millisecsミリ秒間待機し、thisを返します。
```

```java
pageObject.sleep(500);
```

### <a name="po_context_contextHandle">PageObject context(String contextHandle) </a>
```
WebDriverのコンテキストをcontextHandleに切り替え、thisを返します。
```

```java
pageObject.context("WEBVIEW");
```

### <a name="po_nativeView_">PageObject nativeView() </a>
```
WebDriverのコンテキストをネイティブアプリに切り替え、thisを返します。
```

```java
pageObject.nativeView();
```

### <a name="po_webView_">PageObject webView() </a>
```
WebDriverのコンテキストをWebViewに切り替え、thisを返します。
```

```java
pageObject.webView();
```

### <a name="po_swipe_startx_starty_endx_endy_duration">PageObject swipe(int startx, int starty, int endx, int endy, int duration) </a>
```
画面をスワイプし、thisを返します。
```

```java
pageObject.swipe(600, 300, 100, 300, 500);
```

### <a name="po_sendKeyEvent_key">PageObject sendKeyEvent(int key) </a>
```
キー入力を行い、thisを返します。
```

```java
pageObject.sendKeyEvent(AndroidKeyCode.BACK);
```

### <a name="po_initElements">void initElements() </a>
```
@FindBy, @FindBysアノテーションからWebElementを初期化します。
PageFactory.initElements()と同等です。
```

### <a name="po_initAppiumElements">void initAppiumElements()</a>
```
@AndroidFindBy, @AndroidFindBysアノテーションからWebElementを初期化します。
PageFactory.initElements()にAppiumFieldDecoratorを渡した場合と同等です。
```

----

## <a name="Automation"> Automation </a>
- [APPIUM](#a_appium)
- [SELENDROID](#a_selendroid)
- [toString()](#a_toString_)

### <a name="a_appium"> APPIUM </a>
```
Appium実行モードにおけるAppiumモードを表します。

AppiumモードはAndroid 4.2(APIレベル 17)以上でのみ動作します。
```

### <a name="a_selendroid"> SELENDROID </a>
```
Appium実行モードにおけるSelendroidモードを表します。

Android 4.1以前の端末を利用する場合、こちらを利用します。
```

### <a name="a_toString_">String toString() </a>
```
Automationオブジェクトの文字列表現を返します。
```

```java
Automation.APPIUM.toString(); // "Appium"
```

----

# <a name="page_links">参考情報</a>
Scirocco Cloudで独自に実装している機能もありますが、基本的にはAppiumを直に利用する場合と変わりありません。
テストコードの作成にあたっては下記のリンクが参考になるかと思います。

- [Appium Java Client](https://github.com/appium/java-client)
- [Appium Java Client Javadoc](http://appium.github.io/java-client/)

```
JavaクライアントAPIのJavadocです。
クラスリファレンスに記載されていない内容についてはこちらをご参照ください。
```

- [Selendroid](http://selendroid.io/)

```
Selendroidの技術情報、サンプルなどが掲載されています。
```

- [Appium](http://appium.io/)
- [Appium Documentation](http://appium.io/slate/en/v1.3.2/?java#)

```
Appiumのドキュメントです。
技術情報やスクリプトサンプル、GUIアプリケーションなど掲載内容は多岐に渡ります。
```

- [Selenium WebDriver](http://docs.seleniumhq.org/projects/webdriver/)
- [Selenium WebDriver Javadoc](http://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/WebDriver.html)

```
Scirocco Cloud、Appium、Selendroidでの拡張部分以外のAPIについてはこちらをご参照ください。
```