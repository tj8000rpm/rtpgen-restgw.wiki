## OSのインストール
今回の例では CentOS Cloud imageを使って、OpenStack上で構築します。

構築時のバージョンは下記のとおりです。
- CentOS-7-x86_64-GenericCloud-1901.qcow2.xz

http://cloud.centos.org/centos/7/images/


基本的にはRtpgenと同じサーバ上に本RESTgwも展開していただくことを想定しています。

## 必要パッケージのインストール

### Python 3のインストール
Pythonのバージョンが3でテストしていますので``ius-release``からリポジトリを追加します。
```bash
sudo yum install -y https://centos7.iuscommunity.org/ius-release.rpm
sudo yum install -y python36u python36u-libs python36u-devel python36u-pip
sudo pip3.6 install --upgrade pip
```

### nginxとuwsgi/必要ライブラリのインストール
```bash
sudo yum install -y git nginx
sudo pip3.6 install uwsgi protobuf flask
```

## nginxの設定

設定ファイルを変更してルートディレクトリのバックエンドにuwsgiを指定します。
```bash
sudo vi /etc/nginx/nginx.conf
```

```diff
--- nginx.conf.orig     2018-03-06 09:27:29.000000000 +0000
+++ nginx.conf  2019-04-23 02:40:54.364544697 +0000
@@ -45,6 +45,8 @@ http {
         include /etc/nginx/default.d/*.conf;

         location / {
+            include uwsgi_params;
+            uwsgi_pass unix:///var/run/rtpgen_restgw_uwsgi.sock;
         }

         error_page 404 /404.html;
```

自動起動をenableにし、起動します。　
```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

uwsgiのUNIXドメインソケットがSELINUXにはじかれるため、selinuxを無効化します。

```bash
setenforce 1
```

```bash
vi /etc/selinux/config
```

```diff
--- /etc/selinux/config.orig    2019-01-28 20:57:44.632322000 +0000
+++ /etc/selinux/config 2019-04-23 03:40:15.845544697 +0000
@@ -4,7 +4,7 @@
 #     enforcing - SELinux security policy is enforced.
 #     permissive - SELinux prints warnings instead of enforcing.
 #     disabled - No SELinux policy is loaded.
-SELINUX=enforcing
+SELINUX=disabled
 # SELINUXTYPE= can take one of three values:
 #     targeted - Targeted processes are protected,
 #     minimum - Modification of targeted policy. Only selected processes are protected.
```

## RESTgwのダウンロード

```bash
cd ~/work/
git clone https://github.com/tj8000rpm/rtpgen-restgw.git
cd rtpgen-restgw/
```

## uwsgiファイルの編集
uwsgiのUNIXドメインソケットパスを上記nginxの設定ファイルに指定したパスに編集します。

```bash
vi uwsgi.ini
```

```diff
--- uwsgi.ini.orig      2019-04-23 02:30:20.743544697 +0000
+++ uwsgi.ini   2019-04-23 02:47:47.150544697 +0000
@@ -3,7 +3,7 @@ module = rtpgen_restgw
 callable = app
 master = true
 processes = 1
-socket = /tmp/uwsgi.sock
+socket = /var/run/rtpgen_restgw_uwsgi.sock
 chmod-socket = 666
 vacuum = true
 die-on-term = true
```

uwsgi経由でRESTgwを起動します。
RESTgwの起動前にRtpgenを起動する必要があるので、事前に起動します。
別ウィンドウや別セッション等で事前に起動してください（screen等の利用を推奨）。

```bash
sudo mkdir -p /var/run/uwsgi && sudo chown nginx.nginx /var/run/uwsgi
sudo uwsgi --ini uwsgi.ini --uid nginx -gid nginx
```

下記``server started...``の文字が表示されれば起動準備が完了です。

```log
2019-04-23 02:55:59,473:289:INFO:Syncronize resource from southbound...
2019-04-23 02:55:59,833:503:INFO:server started...
2019-04-23 02:55:59,833:505:DEBUG:session informations were initialized...
2019-04-23 02:55:59,833:507:INFO:API interface is up...
2019-04-23 02:55:59,833:508:DEBUG:API binded 0.0.0.0:5000...
```

## 動作確認
``curl``コマンドを用いて動作を確認します。

正しくuwsgiの接続等ができていると下記のリクエストに対してjson形式でエラーリプライが帰ってきます。

```bash
curl localhost
```

```json
{"error":"not found","result":404}
```
