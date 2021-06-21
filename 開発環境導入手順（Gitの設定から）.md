# 🔑 GitHubのssh設定
以下は秘密鍵名称をデフォルトの「id_rsa」とする前提。他の名前を付けたい場合はconfigを書く必要があるのでググること。

## sshキーを作成
RSA公開鍵・秘密鍵を生成する。以下のコマンドを叩けばOK。以前はWindowsの場合コマンドのインストールから必要だったが、Windows10にはOpenSSHがプリインストールされている。

```bash
# -C はコメントなのでなくてもいい。GitHubのメールアドレスを入れるのが一般的らしい
# コマンドを叩くといくつか質問されるが、Enterを連打すればよい
ssh-keygen -t rsa -b 4096 -C example@mail.com
# 公開鍵をクリップボードにコピーしておく
cat ~/.ssh/id_rsa.pub | clip # Windows
pbcopy < ~/.ssh/id_rsa.pub   # 他OS
```

## GitHubに公開鍵を登録
1. GitHubにログインする
2. GitHubにアクセスして、右上の自分のアイコンをクリックして「Settings」をクリック
3. 「SSH and GPG keys」をクリック
4. 「New SSH Key」をクリック
5. 「Title」に好きな名前を、「Key」にコピーした公開鍵をペーストして、Addをクリック

# 🚀 Node.js v10.17.0 のコンテナを用意する
作業用ディレクトリを用意する。何でもよいが以下では「~/docker」とする。
```bash
mkdir ~/docker
cd ~/docker
```

今回Dockerコンテナ内からGitHubにアクセスしたい。前準備として作業用ディレクトリにSSH鍵をコピーしておく。
```bash
cp ~/.ssh/id_rsa ./
cp ~/.ssh/id_rsa.pub ./
```

Dockerイメージの設定ファイルである「Dockerfile」を作成する。
「Dockerfile」という空ファイルを作成し、以下の内容を書き込む。
```
FROM node:10.17.0

COPY id_rsa /root/.ssh/
COPY id_rsa.pub /root/.ssh/
RUN chmod 400 /root/.ssh/*

VOLUME ["/root/e-ne"]

EXPOSE 3000

WORKDIR /root/e-ne
```

この時点で作業用ディレクトリの内容は以下のようになっているはず。
![推奨拡張をインストール](https://github.com/slc-hacking-open/e-ne/wiki/images/20191111_DockerFolder.png)

この状態でDockerイメージをビルドする。
オプション`-t e-ne:miyagon`はイメージにタグ（名前）付けるだけなのでなんでもよい。
```bash
docker build . -t e-ne:miyagon
```

ビルドしたイメージが存在することを確認しておく。
```bash
docker image ls
```

コンテナにマウントするディレクトリを用意する。
以降の手順で、用意したディレクトリ内にローカルリポジトリを設置することになる。
```bash
mkdir ~/e-ne
```

コンテナを立てる。
```bash
docker run -it -d --name e-ne -p 3000:3000 -v ~/e-ne:/root/e-ne e-ne:miyagon
```

エラーが出なければ完了。

# 📥 コンテナ内でe-neリポジトリをクローンする
コンテナ内でgitの設定をした上で、e-neリポジトリをクローンする。
コンテナ内でコマンドを叩くため`docker exec`コマンドでコンテナにアタッチする。
```bash
docker exec -it e-ne /bin/bash
```

無事コンテナにアタッチできたら、以下のコマンドを叩いてgit設定とクローンを実施する。
```
ssh -T git@github.com # ←これは動作確認。ここがエラーになったら何か失敗している。
git config --global user.name YOUR_GITHUB_ID
git config --global user.email YOUR_GITHUB_EMAIL
git clone git@github.com:slc-hacking-open/e-ne.git ./
```

うまくいったら`exit`でコンテナを抜ける。

# 📝 VSCodeでコンテナを開く
VSCodeからコンテナ（e-ne）にアクセスする。
コンテナ内の「/root/e-ne」ディレクトリを開くと、クローンしてきたリポジトリ内容が確認できる。

リポジトリにVSCodeの設定ファイルを置いてあるので、開くとすぐに拡張機能をインストールするようポップアップが出るので「Install All」を選択する。
（※VSCodeではコンテナごとに拡張機能をインストールする必要がある）

![推奨拡張をインストール](https://github.com/slc-hacking-open/e-ne/wiki/images/20191111_VSCodeInstallAll.png)

拡張機能のインストールが完了したら、適用するために一度すべてのVSCodeを閉じてから、再度コンテナにアクセスする。

うまく拡張機能適用できれば、ESLintやPrettierが動き出すようになっている。
無茶苦茶なインデントでコードを保存したり、「var」で変数宣言したりして保存すると、
自動で直されたり注意メッセージが出たりする。App.tsxなどで試されたい。

# ローカル環境の構築編
Tortoise Gitのインストール

後ほど反映

### 🎊END🎊 