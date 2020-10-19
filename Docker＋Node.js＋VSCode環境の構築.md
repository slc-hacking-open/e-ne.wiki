### Docker Desktop for Windows をインストール
今回はNode.jsをDockerコンテナ上で利用することとします。  
なお、ローカルへのNode.js直接インストールは、バージョン変更が面倒になるのでおすすめしません。

### 前準備（Hyper-Vの有効化）　
※Windowsのみ

DockerはLinuxのファイルシステムを利用した仮想化システムです。WindowsではHyper-Vを利用して仮想化を実現しています。

1. コントロールパネル > プログラムと機能 > Windows機能の有効化または無効化　を開く
2. Hyper-Vにチェックを入れる
3. 念のためWindowsを再起動する

![Hyper-V設定画面](https://user-images.githubusercontent.com/57618111/96415697-ea5f3800-1229-11eb-8011-505105b67c30.png)

### Dockerインストール手順
1. [このページ](https://docs.docker.com/docker-for-windows/install/)から、インストーラをダウンロードする
2. その際、DockerHubへのサインインを求められるのでアカウントを作成しておく
3. インストーラを起動して、何回かYesをクリックしたら完了
4. スタートメニューからDocker Desktopを起動
![ツールバーにクジラ表示](https://user-images.githubusercontent.com/57618111/96416583-2646cd00-122b-11eb-8a5f-85368849590f.png)

　　ここにクジラが表示されたら起動完了です。

### ドライブ共有設定
WindowsのドライブをDockerコンテナと共有できるようにしておきます。

1. クジラを右クリックしてSettingsを選択
2. Shared Drives から共有したいドライブをチェックしてApplyする
![ドライブ共有設定画面](https://user-images.githubusercontent.com/57618111/96416890-935a6280-122b-11eb-8e88-eac70d109b8b.png)

### VSCode をインストール
入力補完やESLint自動適用などのプラグインが便利なエディタです。

### VSCodeインストール手順
1. [このページ](https://code.visualstudio.com/)からインストーラをダウンロードする
2. インストーラを実行する

### VSCode日本語化手順
日本語化もしておくと見やすいです。Extensionsを開いて「japanese」などで検索すると日本語拡張が見つかります。
![VSCode日本語拡張](https://user-images.githubusercontent.com/57618111/96419672-6c059480-122f-11eb-8800-ef1b0b05246a.png)

「使用法」欄のconfig設定はしなくても日本語化される場合もあります。

日本語表示はこんな感じ。
![日本語化後の画面](https://user-images.githubusercontent.com/57618111/96419810-9ce5c980-122f-11eb-81b0-d26147db01b0.png)


### VSCodeでDocker上のNode.jsプロジェクトを開く
### DockerでNode.jsコンテナを起動する
1. コマンドプロンプトかPowerShellで起動コマンドを叩く
```
docker container run -it -d --name sample -p 3000:3000 -v C:\Users\username\Development\myproj:/root/myproj -w /root/myproj node:10.17.0 /bin/bash
```
　各コマンド・オプションの意味は以下

* docker container run：コンテナ起動コマンド
* -it：ホスト（Windows）のターミナル操作をコンテナの標準入出力に紐づける
* -d：デタッチモードで起動する（バックグラウンドで起動する）
* --name myproj：myprojという名前を付ける
* -p ３000:３000：ホスト3000ポートをコンテナ3000ポートに紐づける
* -v C:\...\myproj:/root/myproj：ホストの「C:...\myproj」を、コンテナの「/root/myproj」で参照可能にする
* -w /root/myproj：作業ディレクトリ（コンテナ起動時の）を「/root/myproj」にする
* node:10.17.0：起動するイメージを「node:10.17.0」に指定  

　起動中コンテナの確認コマンドは以下です。
```
　docker container ls
```
![Dockerコンテナ起動確認](https://user-images.githubusercontent.com/57618111/96420327-56449f00-1230-11eb-9c12-5ed1abfa01f8.png)

### VSCodeで起動したコンテナを開く
まず日本語拡張と同様の手順で「Remote Development」拡張をインストールします。  
リモートエクスプローラーペインが追加され、さっき起動したmyprojコンテナが見えるようになります。

![コンテナ一覧](https://user-images.githubusercontent.com/57618111/96420424-74aa9a80-1230-11eb-8e2e-62ff4fdbc2f2.png)

次にコンテナにアタッチします。Connect to Container ボタンをクリックするとアタッチできます。  
アタッチ直後にはVSCodeの設定ファイルが開かれれると思います。保存しておけばよいです。 
ただ同一イメージからコンテナを立ち上げると設定が引き継がれるので注意してください。  

![コンテナアタッチ操作](https://user-images.githubusercontent.com/57618111/96420720-cd7a3300-1230-11eb-9e2c-98c5905e7fd0.png)

アタッチ完了したらエクスプローラーでコンテナ上のディレクトリが見れるようになります。

![コンテナアタッチ完了](https://user-images.githubusercontent.com/57618111/96420776-e1259980-1230-11eb-9b0e-cd43dfda3da4.png)

ディレクトリが開いていなかったら「フォルダーを開く」から開けます。

![コンテナ内のディレクトリを開く操作](https://user-images.githubusercontent.com/57618111/96420913-0fa37480-1231-11eb-8f54-6c531906d606.png)

### Node.js 動作確認
動作確認のため、HelloWorldしてみます。hello.jsを作成します。

![hello js](https://user-images.githubusercontent.com/57618111/96421065-48434e00-1231-11eb-8884-cbe8bc3c31d9.png)

次に「ターミナル > 新しいターミナル」からターミナルを開きましょう。

![ターミナルを開く](https://user-images.githubusercontent.com/57618111/96421351-a3754080-1231-11eb-8e69-be5a9f0d5df4.png)

ちゃんとコンテナのターミナルを開いてくれます！VSCodeべんり！ node hello.jsでメッセージが表示されました！

![動作確認](https://user-images.githubusercontent.com/57618111/96421463-c69ff000-1231-11eb-9eee-baa5e46e293a.png)