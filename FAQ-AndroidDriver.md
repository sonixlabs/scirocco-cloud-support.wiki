## Q.ボタンクリックの座標がずれる

- これはdriver.findElement()で取得した要素の座標と、端末上に表示されている実際の要素の座標がずれてしまうのが原因です。特に、テスト対象のWebサイトがスマートフォン用に最適化されていない場合に多く発生します。
- 座標のずれの問題を防ぐには、executeScriptを使ってクリックイベントを発生させます。

~~~
  public void clickElement(By by) throws InterruptedException {
    clickElement(driver.findElement(by));
  }

  public void clickElement(WebElement element) throws InterruptedException {
    ADUtil.printTraceLog(element);
    String script = ""
      + "var clickEvent = document.createEvent('MouseEvents');"
      + "clickEvent.initEvent('click', true, true);"
      + "arguments[0].dispatchEvent(clickEvent);";
    driver.executeScript(script, element);
    Thread.sleep(3000);
  }

  public void testClick() throws InterruptedException {
    //driver.findElement(By.cssSelector(".button-a")).click();
    clickElement(By.cssSelector(".button-a"));
  }
~~~

## Q.セレクトボックスの値を選択したい

- findElementでselect要素を取得し、sendKeysで選択したいoptionのvalueを指定します。
~~~
driver.findElement(By.name("birth_year_list")).sendKeys("2014(平成26)");
~~~

## Q.findElement等のタイムアウト時間を指定したい

~~~
  @Override
  protected void setUp() {
    driver = ADUtil.getDriver();
    driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
  }
~~~

## Q.新規ウィンドウで開かれたページを操作・キャプチャしたい

- WebDriverは各ウィンドウの情報をウィンドウハンドルという形で持っています。ウィンドウハンドルを利用することで操作の対象となるウィンドウを切り替えることができます。
- ウィンドウハンドルは1、2のような連番にはなっていないため、現在のウィンドウハンドルとウィンドウハンドル一覧を比較して切り替える先を取得します。
- driver.switchTo().window()には、ウィンドウハンドルまたはウィンドウの名前を渡します。

~~~
// 現在AndroidDriverが操作対象としているウィンドウのハンドルを取得
String currentHandle = driver.getWindowHandle();

// 新規ウィンドウが開くリンクをクリック
driver.findElement(By.cssSelector("a[target='_blank']")).click();
Thread.sleep(3000);

// AndroidDriverが操作可能な全ウィンドウのハンドルを取得
Set<String> handles = driver.getWindowHandles();
for (String handle : handles) {
  // 新しいウィンドウは現在のウィンドウと別のハンドルを持っているため、
  // ハンドルの異なるウィンドウを調べてswitchToで操作対象を切り替える
  if (! handle.equals(currentHandle)) {
    driver.switchTo().window(handle);
    Thread.sleep(1000);
    break;
  }
}

// 新規ウィンドウのスクリーンショットを取得
ADUtil.getScreenShot();
~~~

