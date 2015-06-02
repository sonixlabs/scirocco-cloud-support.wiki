## APIキーを取得

1. Scirocco Cloudにログインして[APIキー画面](https://www.scirocco-cloud.com/users/api_key)を開きます。
1. 「APIキーを生成」ボタンを押下して、APIキーを作成します。

![get_api_key](images/scirocco-cloud-api/get_api_key.png)


## テスト対象のプロジェクトのID(project_id)を調べる

1. [Scirocco API](https://www.scirocco-cloud.com/swagger) > projects > GET /api/v1/projectsを開きます。
1. api_keyを指定して「Try it out!」 ボタンを押下すると、プロジェクトの一覧が表示されます。

![projects](images/scirocco-cloud-api/projects.png)

## テスト対象のクラスのID(test_class_id)を調べる

1. [Scirocco API](https://www.scirocco-cloud.com/swagger) > tests > GET /api/v1/testsを開きます。
1. api_key,project_idを指定して「Try it out!」 ボタンを押下すると、テストクラスの一覧が表示されます。

![tests](images/scirocco-cloud-api/tests.png)

## テスト対象の端末のID(device_id)を調べる

1. [Scirocco API](https://www.scirocco-cloud.com/swagger) > devices > GET /api/v1/devicesを開きます。
1. api_key,project_idを指定して「Try it out!」 ボタンを押下すると、端末の一覧が表示されます。

![devices](images/scirocco-cloud-api/devices.png)

## Jenkinsからapkのアップロードとテストの実行をする

### Jenkinsサーバの用意

* サーバに[Jenkinsをインストール](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins)します。
* 上記のサーバに[scirocco-rb](https://github.com/sonixlabs/scirocco-rb)をインストールします。

~~~
$ gem install scirocco -v 0.1.2
~~~

### Jenkinsの設定

* Jenkinsで新規のジョブを作成(フリースタイル・プロジェクトのビルド)
* ビルド手順の追加 > シェルの実行
* 「シェルスクリプト」欄に以下のように入力します

~~~
# Configuration
API_KEY=XXXXX
PROJECT_ID=XXX
APP_PATH=./MainActivity.apk
TEST_CLASS_ID=XXX
DEVICE_ID=XXXXXXXXX

# Upload apk
scirocco upload_app $PROJECT_ID $APP_PATH --api-key $API_KEY

# Do the test
scirocco run_test $TEST_CLASS_ID $DEVICE_ID --poll --api-key $API_KEY
~~~

![jenkins_job](images/scirocco-cloud-api/jenkins_job.png)

* 設定を保存します。
* ビルドの実行を行い、コンソール出力で結果を確認してください。
