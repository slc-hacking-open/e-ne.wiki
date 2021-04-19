## 頭の整理で作った概念モデル

![概念モデル](https://raw.githubusercontent.com/wiki/slc-hacking-open/e-ne/images/conceptual-model.png)

## 前提知識となる参考サイト

- [REST 入門 基礎知識](https://qiita.com/TakahiRoyte/items/949f4e88caecb02119aa)
- [翻訳: WebAPI 設計のベストプラクティス](https://qiita.com/mserizawa/items/b833e407d89abd21ee72)

## いいねカードでの API 設計案

### 改定前

#### /enecards

- GET
  - リスエストボディに ID 指定があれば単体取得。なければリスト取得
- PUT
  - 共感数の更新
- POST
  - いいねカードの登録
- DELETE
  - いいねカードの削除

#### /eneusers

- GET
  - リクエストボディに ID 指定があれば単体取得。なければリスト取得
- PUT
  - 現在実装なし
- POST
  - 現在実装なし
- DELETE
  - 現在実装なし

### 改定後

[こちらを参照](https://raw.githubusercontent.com/wiki/slc-hacking-open/e-ne/develop/redoc-static.html)
