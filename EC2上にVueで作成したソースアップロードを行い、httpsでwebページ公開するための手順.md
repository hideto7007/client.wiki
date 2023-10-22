
#### 事前準備
- EC2インスタンス作成
- ドメイン発行(DNS済み)


### EC2インスタンスのセットアップ
- 最初に、EC2インスタンスをセットアップします。インスタンスを起動し、SSHで接続します。必要なセキュリティグループとキーペアを設定します。

### ソースをサーバー上にアップロード
```bash
git clone <clone対象のurl>
```

### Node.jsとnpmのインストール
- Vue 3アプリケーションを実行するために、Node.jsとnpmをEC2インスタンスにインストールします。

```bash
sudo apt update
sudo apt install nodejs
sudo apt install npm
```


### Vue 3アプリのアップロード
- ローカルで開発したVue 3アプリケーションのビルド済みファイルをEC2インスタンスにアップロードします。これには、scp コマンドやFTPなどの方法を使用できます。

### Vue 3アプリのビルド
- EC2インスタンス上でVue 3アプリケーションをビルドします。アプリケーションのルートディレクトリに移動し、次のコマンドを実行します。

```bash
npm install  # 依存関係のインストール
npm run build  # アプリのビルド
```
- ビルドが完了すると、dist ディレクトリにビルドされたファイルが生成されます。

### Webサーバーのセットアップ
- ApacheやNginxなどのWebサーバーソフトウェアをEC2インスタンスにインストールし、設定します。ここではApacheを例に挙げます。Apacheをインストールする場合は、以下のコマンドを使用します。

```bash
sudo apt install apache2
```

### Vue 3アプリの公開
- dist ディレクトリにビルドされたファイルをWebサーバーの公開ディレクトリにコピーします。通常、Apacheでは /var/www/html がデフォルトの公開ディレクトリです。

```bash
sudo cp -r ~/money_management/client/dist/* /var/www/html/
```


### Apacheの再起動
- Apacheを再起動して、Vue 3アプリケーションが公開されるようにします。

```bash
sudo systemctl restart apache2
```


- これで、EC2インスタンス上でVue 3アプリケーションが起動され、Webブラウザからアクセスできるはずです。EC2インスタンスのパブリックIPアドレスまたはDNS名にアクセスして、Vueアプリケーションが表示されることを確認してください。



## ssl証明書を使ってhttps通信化にする方法
- ドメイン発行
  - お名前ドットコムやAWS Route53など
  - お名前ドットコムで発行した場合、DNS設定を行う(Route53の場合、AWS内で完結するため必要ない)
    - DNS設定画面→ドメイン選択→DNSレコード設定を利用する→ホスト名追加でEC2のパブリックipアドレスを指定(反映に少し時間がかかる)
- EC2インスタンス上で以下のコマンドと設定を行う
```bash
// Let's Encriptをインストール
sudo wget --no-parent -A 'epel-release-*.rpm' https://dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/
sudo apt update
sudo apt install certbot python3-certbot-apache

// virtualhostからドメインとwebページ表示パスを指定
// 以下を参考
sudo nano /etc/apache2/sites-available/mywebsite.conf

<VirtualHost *:80>
    DocumentRoot /var/www/html/index.html
    ServerName incomeflowpro.net 設定済みDNS

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
    DocumentRoot /var/www/html/index.html
    ServerName incomeflowpro.net 設定済みDNS

    SSLEngine on
    SSLCertificateFile /home/ubuntu/ssl/cert.crt
    SSLCertificateKeyFile /home/ubuntu/ssl/private.key

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

sudo certbot --apache -d <example.com:DNS設定済みドメイン名>

sudo apachectl configtest
Syntax OK→OKが出ればSSL証明書の設定が完了

sudo systemctl restart apache2

// クローンが自動設定されてるか確認
cat /etc/cron.d/certbot

0 */12 * * * root test -x /usr/bin/certbot -a \! -d /run/systemd/system && perl -e 'sleep int(rand(43200))' && certbot -q renew
が出力されればOK

```

#### https通信でwebページが表示されれば完了！


### 本番環境に差分取り込んでbuild実施手順
- 更新したソースとnpm run buildでbuildする
- ローカルや開発環境で更新したソースをgit commit→git push
- 作業ブランチの差分をmainブランチに取り込み git merge
- サーバー上に移動して差分取り込み git pull
- 以下のコマンド実行して apache で起動する際のソース更新
```bash
sudo cp -r <対象ディレクトリ>/dist/* /var/www/html/
sudo systemctl restart apache2
```


### https通信でwebページが表示されないとき
- EC2が起動してない
- お名前ドットコムのドメインに設定してるDNSのIPアドレスが異なる