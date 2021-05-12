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

名前を適当に入力して次へ
<img width="1164" alt="スクリーンショット 2021-05-10 13 40 01" src="https://user-images.githubusercontent.com/57618111/117606636-445b2700-b195-11eb-9fa0-449743bcbcbc.png">

step2はデフォルトの設定で次へ、step3で内容確認して環境を作成
<img width="1111" alt="スクリーンショット 2021-05-10 13 41 51" src="https://user-images.githubusercontent.com/57618111/117606766-8a17ef80-b195-11eb-882d-96866e0ce365.png">

リポジトリをクローン（e-ne_lambdaリポジトリのURLを入力　https://github.com/slc-hacking-open/e-ne_lambda.git）
<img width="1195" alt="スクリーンショット 2021-05-10 13 44 25" src="https://user-images.githubusercontent.com/57618111/117606934-e67b0f00-b195-11eb-8cae-417d9d853426.png">

隠れてしまっていますが、黒四角に白い横線が入っているアイコンをクリックすると、gitの各操作ができます
<img width="1271" alt="スクリーンショット 2021-05-10 14 31 13" src="https://user-images.githubusercontent.com/57618111/117610379-98b5d500-b19c-11eb-9a5a-901545dafbb5.png">

AWSタブのlambdaから、編集したいlambdaを選択して右クリック→Import
<img width="1271" alt="スクリーンショット 2021-05-10 14 35 01" src="https://user-images.githubusercontent.com/57618111/117610834-5b9e1280-b19d-11eb-9694-437943082543.png">

Select a different folder を選択し、lambdaと同名のフォルダを選択
（上書きされちゃうけど良い？みたいなことを聞かれますが、そのまま上書きします）
<img width="1271" alt="スクリーンショット 2021-05-10 14 41 47" src="https://user-images.githubusercontent.com/57618111/117611173-fa2a7380-b19d-11eb-8b2b-0a7894a3b270.png">

色々ファイルがありますが、修正するのは「lambda_function.py」のみです。
<img width="1328" alt="スクリーンショット 2021-05-10 15 11 31" src="https://user-images.githubusercontent.com/57618111/117614602-81c6b100-b1a3-11eb-92f9-4b1d3237214f.png">


# デプロイ


# テスト方法

## cloud9上でのテスト

## Lambda画面でのテスト
テストしたいlambdaでテストタブを開き、テストイベントを設定、テストボタンを押すと実行できる。
<img width="1193" alt="スクリーンショット 2021-05-10 17 56 54" src="https://user-images.githubusercontent.com/57618111/117633798-55b62a80-b1b9-11eb-8d1a-f2321097384b.png">

実行結果が表示される。
<img width="1197" alt="スクリーンショット 2021-05-10 17 59 07" src="https://user-images.githubusercontent.com/57618111/117634274-afb6f000-b1b9-11eb-9d5c-350f8a9611a9.png">

## APIGateway経由のテスト
テストしたいlambdaのAPIGatewayを開き、テストをクリック。
次画面でメソッドやパスパラメータ、リクエスト本文などを入力し、テストを押下して実行
<img width="1196" alt="スクリーンショット 2021-05-10 18 05 48" src="https://user-images.githubusercontent.com/57618111/117635181-8a76b180-b1ba-11eb-8fdd-fbb9c19790c6.png">


## lambda実行ログの確認
cloudwatchというサービスから確認できる。
<img width="1196" alt="スクリーンショット 2021-05-10 18 03 11" src="https://user-images.githubusercontent.com/57618111/117634648-19cf9500-b1ba-11eb-8b6a-3764f29cebb6.png">










