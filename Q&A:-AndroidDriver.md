# ボタンクリックが失敗する

- これはdriver.findElement()で取得した要素の座標と、実際の要素の座標がずれているのが原因です。特に、テスト対象のWebサイトがスマートフォン用に最適化されていない場合に多く発生します。
- 以下のように、executeScriptを使って、クリックイベントを発生させると解決します。

~~~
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