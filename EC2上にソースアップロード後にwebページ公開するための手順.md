

## EC2インスタンスのセットアップ
- 最初に、EC2インスタンスをセットアップします。インスタンスを起動し、SSHで接続します。必要なセキュリティグループとキーペアを設定します。

## Node.jsとnpmのインストール
- Vue 3アプリケーションを実行するために、Node.jsとnpmをEC2インスタンスにインストールします。

```bash
sudo apt update
sudo apt install nodejs
sudo apt install npm
```


## Vue 3アプリのアップロード
- ローカルで開発したVue 3アプリケーションのビルド済みファイルをEC2インスタンスにアップロードします。これには、scp コマンドやFTPなどの方法を使用できます。

## Vue 3アプリのビルド
- EC2インスタンス上でVue 3アプリケーションをビルドします。アプリケーションのルートディレクトリに移動し、次のコマンドを実行します。

```bash
npm install  # 依存関係のインストール
npm run build  # アプリのビルド
```
- ビルドが完了すると、dist ディレクトリにビルドされたファイルが生成されます。

## Webサーバーのセットアップ
- ApacheやNginxなどのWebサーバーソフトウェアをEC2インスタンスにインストールし、設定します。ここではApacheを例に挙げます。Apacheをインストールする場合は、以下のコマンドを使用します。

```bash
sudo apt install apache2
```

## Vue 3アプリの公開
- dist ディレクトリにビルドされたファイルをWebサーバーの公開ディレクトリにコピーします。通常、Apacheでは /var/www/html がデフォルトの公開ディレクトリです。

```bash
sudo cp -r ~/money_management/client/dist/* /var/www/html/
```


## Apacheの再起動
- Apacheを再起動して、Vue 3アプリケーションが公開されるようにします。

```bash
sudo systemctl restart apache2
```


- これで、EC2インスタンス上でVue 3アプリケーションが起動され、Webブラウザからアクセスできるはずです。EC2インスタンスのパブリックIPアドレスまたはDNS名にアクセスして、Vueアプリケーションが表示されることを確認してください。