## Q.ボタンクリックが失敗します(座標ずれ)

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

## Q.findElement等のタイムアウト時間を指定したい。

~~~
  @Override
  protected void setUp() {
    driver = ADUtil.getDriver();
    driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
  }
~~~