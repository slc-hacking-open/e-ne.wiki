# 修正対象

APIGateway 
・eneUsers 
・eneCards
<img width="1271" alt="スクリーンショット 2021-05-10 14 57 44" src="https://user-images.githubusercontent.com/57618111/117613099-4cb95f00-b1a1-11eb-9c84-2cd1810cd918.png">

Lambda 
・enedbfuncRdsUsers 
・enedbfuncRdsUsers 
<img width="1291" alt="スクリーンショット 2021-05-10 15 08 17" src="https://user-images.githubusercontent.com/57618111/117613337-b6396d80-b1a1-11eb-955f-352f553a6a20.png">


# cloud9

AWSが提供している、ブラウザ上でコード記述、実行、デバッグができる開発環境。

## 使用方法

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


# テスト方法




# デプロイ






