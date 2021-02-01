## RDS × lambda

lambdaはイベントやリクエストのたびにコンテナが起動され、そのタイミングでDBへのコネクションが張られるため、同時に処理すべきリクエスト数分のコネクションが張られることになる。  
RDBMSは同時接続数に限界があるため、DBへの都度接続のオーバーヘッドを回避したいが、コンテナ間でコネクションプールを共有することは難しいため、スケールアップが前提のRDSにおいて、lambdaとRDSの組み合わせはアンチパターンと言われてきた。

## RDS Proxy登場

lambdaとRDSのコネクションプールの役目をRDS Proxyが担うことができるようになり、コネクションを有効活用してLambdaからRDSにアクセスできるようになった。

　
# RDS × RDSProxy × lambda の設定
###  参考URL
[AWS LambdaでAmazon RDS Proxyを使用する](https://aws.amazon.com/jp/blogs/news/using-amazon-rds-proxy-with-aws-lambda/)  
[チュートリアル: Amazon VPC で Amazon RDS にアクセスできるように Lambda 関数を設定する](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/services-rds-tutorial.html)  
[Lambda 関数のデータベースアクセスの設定](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/configuration-database.html)  

### lambda　→　RDSProxy
```
#rds settings （環境変数を読みこむ）
RDS_HOST = os.environ.get('RDS_HOST') 　# RDSProxyのエンドポイント
RDS_USERNAME = os.environ.get('RDS_USERNAME')
RDS_PASSWORD = os.environ.get('RDS_PASSWORD')
RDS_DBNAME = os.environ.get('RDS_DBNAME')

conn = pymysql.connect(RDS_HOST, user=RDS_USERNAME, passwd=RDS_PASSWORD, db=RDS_DBNAME, connect_timeout=5)
```

### RDSProxy → RDS
データベースの認証情報をAWS Secrets Manager にシークレットとして保存し、RDS Proxyがこのシークレットを読み取れるようにするIAMポリシーを作成する。

# RDSの停止について
自動停止、自動起動の設定方法
[RDSを自動停止・自動起動する](https://qiita.com/bambis13s/items/a4480a5e0007b01dd95a)  

※インスタンスを停止できる最大期間は7日間で、以降は自動的に起動される仕様になっている