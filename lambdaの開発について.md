# 修正対象

APIGateway （アプリからはAPIGatewayのエンドポイントを経由しLambdaを呼び出します）   
・eneUsers  
・eneCards  
<img width="1271" alt="スクリーンショット 2021-05-10 14 57 44" src="https://user-images.githubusercontent.com/57618111/117613099-4cb95f00-b1a1-11eb-9c84-2cd1810cd918.png">

Lambda  
・enedbfuncRdsUsers  
・enedbfuncRdsCards  
<img width="1291" alt="スクリーンショット 2021-05-10 15 08 17" src="https://user-images.githubusercontent.com/57618111/117613337-b6396d80-b1a1-11eb-955f-352f553a6a20.png">


# 製造

AWSが提供している、cloud9を利用してLamnbaの処理を実装します。  
ブラウザ上でコード記述、実行、デバッグができる開発環境です。  

## cloud9セットアップ

cloud9を検索
<img width="1175" alt="スクリーンショット 2021-05-10 13 27 47" src="https://user-images.githubusercontent.com/57618111/117605907-b7639e00-b193-11eb-8487-bb99060a912d.png">

新規作成
<img width="1133" alt="スクリーンショット 2021-05-10 13 34 20" src="https://user-images.githubusercontent.com/57618111/117606531-05c56c80-b195-11eb-8bdb-4e47f3355e45.png">

名前を入力して次へ
<img width="1164" alt="スクリーンショット 2021-05-10 13 40 01" src="https://user-images.githubusercontent.com/57618111/117606636-445b2700-b195-11eb-9fa0-449743bcbcbc.png">

step2はデフォルトの設定で次へ、step3で内容確認して環境を作成  
作成に少し時間がかかります。
<img width="1111" alt="スクリーンショット 2021-05-10 13 41 51" src="https://user-images.githubusercontent.com/57618111/117606766-8a17ef80-b195-11eb-882d-96866e0ce365.png">

## AWS Toolkit無効化
右上の歯車マーク → AWS SETTINGS → AWS Toolkit をオフ
<img width="1437" alt="スクリーンショット 2021-05-13 10 29 47" src="https://user-images.githubusercontent.com/57618111/118064706-7effd200-b3d6-11eb-92be-ebb10e28526a.png">

## Gitとの連携
リポジトリをクローン（e-ne_lambdaリポジトリのURLを入力　https://github.com/slc-hacking-open/e-ne_lambda.git）
<img width="1195" alt="スクリーンショット 2021-05-10 13 44 25" src="https://user-images.githubusercontent.com/57618111/117606934-e67b0f00-b195-11eb-8cae-417d9d853426.png">

隠れてしまっていますが、黒四角に白い横線が入っているアイコンをクリックすると、gitの各操作ができます
<img width="1271" alt="スクリーンショット 2021-05-10 14 31 13" src="https://user-images.githubusercontent.com/57618111/117610379-98b5d500-b19c-11eb-9a5a-901545dafbb5.png">

## lambdaのインポート
AWS Resourceタブを開き、インポートしたいlambdaを選択して、下矢印ボタンをクリック  
<img width="1198" alt="スクリーンショット 2021-05-13 10 36 27" src="https://user-images.githubusercontent.com/57618111/118065037-385ea780-b3d7-11eb-992b-eacdd0f73724.png">

左側のEnvironmentタブにインポートされたフォルダが表示されます。  
色々ファイルがありますが、修正するのは「lambda_function.py」のみです。  
<img width="1198" alt="スクリーンショット 2021-05-13 10 39 58" src="https://user-images.githubusercontent.com/57618111/118065262-aa36f100-b3d7-11eb-88af-b7bb8eb995e6.png">

## ライブラリのインストール
下側のコンソールでコマンドが入力できる。  
pythonのパッケージ管理ツール「pip」を使用してインストールする。  
lambdaパッケージの階層に移動。
<img width="1440" alt="スクリーンショット 2021-06-10 14 50 14" src="https://user-images.githubusercontent.com/57618111/121472244-e3c14300-c9fb-11eb-9fbb-3b5e5a3c6e67.png">

pip installを実行する。  
（下記はDB接続用のライブラリインストールの例。  
 pip install {インストールしたいライブラリ名}(=={バージョン}） --target .　
<img width="1440" alt="スクリーンショット 2021-06-10 14 58 48" src="https://user-images.githubusercontent.com/57618111/121473004-fa1bce80-c9fc-11eb-8cb1-fa31ffe32db9.png">

インストール完了。
<img width="1434" alt="スクリーンショット 2021-06-10 15 04 11" src="https://user-images.githubusercontent.com/57618111/121473161-32231180-c9fd-11eb-95de-425deee6ee7a.png">

# デプロイ

cloud9で編集したソースを保存し、AWS ResourceタブのLocal Functionsから  
デプロイしたいlambdaを選択して上矢印ボタンをクリックする。  
<img width="1198" alt="スクリーンショット 2021-05-13 10 42 55" src="https://user-images.githubusercontent.com/57618111/118065503-0e59b500-b3d8-11eb-871e-7f9c642fd58f.png">

## 環境変数の設定

DB接続先やID、パスワードなどは、環境変数に設定している。  
AWSのlambdaのページを開き、設定⇨環境変数
<img width="1439" alt="スクリーンショット 2021-06-14 18 20 10" src="https://user-images.githubusercontent.com/57618111/121869820-63714980-cd3d-11eb-8cd0-369d1b583bba.png">

DB接続を追加する場合は、以下のような内容を入力（他のlambdaからコピー）して保存
<img width="1440" alt="スクリーンショット 2021-06-14 18 24 40" src="https://user-images.githubusercontent.com/57618111/121870271-d8448380-cd3d-11eb-9b78-29ad8d5eb9fe.png">


# テスト方法

## cloud9上でのテスト　※RDSへ接続する場合はおそらく不可

AWS ResourceタブのLocal Functionsから  
デプロイしたいlambda（lambdaアイコンがついているほう）を選択して実行マークをクリック  
ペイロードを入力する画面が表示されるため、入力
<img width="1198" alt="スクリーンショット 2021-05-13 10 52 13" src="https://user-images.githubusercontent.com/57618111/118066334-81aff680-b3d9-11eb-87b5-7d443c01982a.png">

「Run」をクリックすると実行し、実行結果が表示される。
lambdaデプロイ前でも実行可能です。
<img width="1198" alt="スクリーンショット 2021-05-13 10 56 07" src="https://user-images.githubusercontent.com/57618111/118066565-e10e0680-b3d9-11eb-85f1-7a9f3371b6cd.png">


## Lambda画面でのテスト
lambdaデプロイ後に実行可能です。
テストしたいlambdaでテストタブを開き、テストイベントを設定、テストボタンを押すと実行できる。
<img width="1193" alt="スクリーンショット 2021-05-10 17 56 54" src="https://user-images.githubusercontent.com/57618111/117633798-55b62a80-b1b9-11eb-8d1a-f2321097384b.png">

〜テストイベントのサンプル〜
```
{
  "httpMethod": "PUT",
  "queryStringParameters": {
    "userid": "111111"
  },
  "pathParameters": {
    "cardid": "4"
  },
  "body": {
    "data": {
      "userid": "111111",
      "sender": "555555",
      "reciever": "666666",
      "contents": "",
      "id": "1",
      "empathyuser": "111111"
    }
  }
}
```

実行結果が表示される。
<img width="1197" alt="スクリーンショット 2021-05-10 17 59 07" src="https://user-images.githubusercontent.com/57618111/117634274-afb6f000-b1b9-11eb-9d5c-350f8a9611a9.png">

※lambda画面でテストした際に以下のエラーとなった場合は、APIGateway経由でテストをするとうまくいったりする。
<img width="1439" alt="スクリーンショット 2021-06-14 18 51 36" src="https://user-images.githubusercontent.com/57618111/121873989-e8f6f880-cd41-11eb-8cb5-ba67ac5025ab.png">

## APIGateway経由のテスト
lambdaデプロイ後に実行可能です。  
テストしたいlambdaのAPIGatewayを開き、テストをクリック。
次画面でメソッドやパスパラメータ、リクエスト本文などを入力し、テストを押下して実行
<img width="1196" alt="スクリーンショット 2021-05-10 18 05 48" src="https://user-images.githubusercontent.com/57618111/117635181-8a76b180-b1ba-11eb-8fdd-fbb9c19790c6.png">


## lambda実行ログの確認
cloudwatchというサービスから確認できる。
<img width="1196" alt="スクリーンショット 2021-05-10 18 03 11" src="https://user-images.githubusercontent.com/57618111/117634648-19cf9500-b1ba-11eb-8b6a-3764f29cebb6.png">

# Gitへのコミット
※良い方法がないか模索中です・・・  
修正した「lambda_function.py」の中身をコピーする
<img width="1198" alt="スクリーンショット 2021-05-13 11 16 52" src="https://user-images.githubusercontent.com/57618111/118068282-110ad900-b3dd-11eb-8727-7fea159763da.png">

Gitからcloneしてきたフォルダの階層にある「lambda_function.py」を開き、ペーストする
<img width="1198" alt="スクリーンショット 2021-05-13 11 21 55" src="https://user-images.githubusercontent.com/57618111/118068535-7c54ab00-b3dd-11eb-9d2c-cc6afa0f0e2e.png">

Source Controlタブで変更したファイルの差分を確認し、コミット、プッシュ
<img width="1198" alt="スクリーンショット 2021-05-13 11 23 26" src="https://user-images.githubusercontent.com/57618111/118068734-d8b7ca80-b3dd-11eb-9140-3f0579ca3b5d.png">











