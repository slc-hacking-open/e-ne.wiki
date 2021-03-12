# ユーザー　[/eneusers{?id}]
ユーザー情報を扱う API です。

HOST: https://aijqfr1cte.execute-api.ap-northeast-1.amazonaws.com/Prod/

Lambda: cloud9-enedbfuncRds-enedbfuncRds-Z5M56XSUPOS0
APIGateway: eneUsers

+ Parameters
    + id: `111111` (string) - ユーザーID　　※省略時は全ユーザー情報を取得

### ユーザー情報取得 [GET]
ユーザー情報を取得します。

+ Response 200 (application/json)
    + body

        ```
        {
          "result" : 1（成功） もしくは 0（失敗）,
          "error" : エラーのときのメッセージ配列,
          "data": {
            "userid": ユーザーID,
            "department": 所属部署,
            "imageurl": プロフィール画像URL,
            "name": 名前,
            "profile": プロフィール文
          }
        }
        ```

# eねカード　[/enecards]
eねカード情報を扱う API です。

HOST: https://hisnuo5r51.execute-api.ap-northeast-1.amazonaws.com/Prod/

Lambda:　cloud9-enedbfuncRdsTimeline-enedbfuncRdsTimeline-1V8O6ENNRQJ5Q
APIGateway: eneCards

+ Parameters
    + userid: `111111` (string) - ユーザーID

### eねカード情報取得 [GET]
eねカード情報を取得します。

+ Response 200 (application/json)
    + body

        ```
        {
            "result" : 1（成功） もしくは 0（失敗）
            "error" : エラーのときのメッセージ配列
            "data" : [
                {   
                    "id": eねカードのID
                    "sender":[ 送り主
                        {
                            "name": 名前
                            "imageurl" プロフィール画像
                        }
                    ], 
                    "reciever":[ 
                        { 
                            "name": 名前
                            "imageurl" プロフィール画像
                        }
                    ],
                    "contents": eね内容
                    "datetime": 更新時間
                    "hasEmpathized": 共感しているかどうか
                    "empathyCount": 共感数
              }
          ]
      }
        ```
### eね投稿 [POST]
eねを投稿します。

+ Request

    + body

        ```
        {
            "data": {
                 "sender": 送り主ユーザーID
                 "reciever": 送り先ユーザーID
                 "contents": 内容
        }
        ```
    
+ Response 200 (application/json)
    + body

        ```
        {
            "result" : 1（成功） もしくは 0（失敗）
            "error" : エラーのときのメッセージ配列
            "data": {
                 "sender": 送り主ユーザーID
                 "reciever": 送り先ユーザーID
                 "contents": 内容
             }
        }
        ```

### 共感数更新 [PUT]
共感数を更新します。

+ Request

    + body

        ```
        {
            "data": {
                "id": eねカードID
                "userid": 共感したユーザーのID
        }
        ```
    
+ Response 200 (application/json)
    + body

        ```
        {
            "result" : 1（成功） もしくは 0（失敗）
            "error" : エラーのときのメッセージ配列
            "data": 更新数
        }
        ```

### eね削除 [DELETE]
eねを削除します。

+ Request

    + body

        ```
        {
            "data": {
                "id": eねカードID
        }
        ```
    
+ Response 200 (application/json)
    + body

        ```
        {
            "result" : 1（成功） もしくは 0（失敗）
            "error" : エラーのときのメッセージ配列
            "data": 削除件数
        }
        ```