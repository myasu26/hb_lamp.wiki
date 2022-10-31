https://httpd.apache.org/docs/current/en/install.html
```
再コンパイル後mod_sslが組み込まれないと勘違いした状態ではまり込んだ以外は特に問題なし
きちんと設定ファイル書いて起動すればモジュールの一覧に出てきました。
コンパイルの段階で組み込まれて一覧に表示されるのではなく、設定してapache再起動した段階で確認できました。
```

apacheのダウンロードと解凍
```
yasu@hblamp:~$ sudo wget https://dlcdn.apache.org/httpd/httpd-2.4.54.tar.gz

yasu@hblamp:~$ wget https://downloads.apache.org/httpd/httpd-2.4.54.tar.gz.asc

yasu@hblamp:~$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key 26F51EF9A82F4ACB43F1903ED377C9E7D1944C66

yasu@hblamp:~$ sudo gpg --verify httpd-2.4.54.tar.gz.asc httpd-2.4.54.tar.gz

yasu@hblamp:~$ sudo tar -zxvf httpd-2.4.54.tar.gz
```

APR と APR-Utilのインストール
```
yasu@hblamp:~$ wget https://dlcdn.apache.org//apr/apr-1.7.0.tar.gz

yasu@hblamp:~$ wget https://www.apache.org/dist/apr/apr-1.7.0.tar.gz.asc

yasu@hblamp:~$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key 1E1F909911C78735

yasu@hblamp:~$ sudo gpg --verify apr-1.7.0.tar.gz.asc apr-1.7.0.tar.gz

yasu@hblamp:~$ sudo tar -zxvf apr-1.7.0.tar.gz

yasu@hblamp:~$ sudo mv apr-1.7.0 httpd-2.4.54/srclib/apr

yasu@hblamp:~$ wget https://dlcdn.apache.org//apr/apr-util-1.6.1.tar.gz

yasu@hblamp:~$ wget https://www.apache.org/dist/apr/apr-util-1.6.1.tar.gz.asc

yasu@hblamp:~$ sudo gpg --verify apr-util-1.6.1.tar.gz.asc apr-util-1.6.1.tar.gz

yasu@hblamp:~$ sudo tar -zxvf apr-util-1.6.1.tar.gz

yasu@hblamp:~$ sudo mv apr-util-1.6.1 httpd-2.4.54/srclib/apr-util
```

PCREのインストール
```
yasu@hblamp:~$ wget https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.39/pcre2-10.39.tar.gz

yasu@hblamp:~$ sudo tar -zxvf pcre2-10.39.tar.gz

yasu@hblamp:~$ cd pcre2-10.39

yasu@hblamp:~/pcre2-10.39$ sudo apt update

yasu@hblamp:~/pcre2-10.39$ sudo apt -y install make

yasu@hblamp:~/pcre2-10.39$ sudo ./configure

yasu@hblamp:~/pcre2-10.39$ sudo apt install gcc

yasu@hblamp:~/pcre2-10.39$ sudo ./configure

yasu@hblamp:~/pcre2-10.39$ sudo make

yasu@hblamp:~/pcre2-10.39$ sudo make install

yasu@hblamp:~$ sudo ln -fs /usr/local/lib/libpcre2-posix.so.3 /lib

yasu@hblamp:~/pcre2-10.39$ sudo pcre2test -C
```
ANSI-Cコンパイラーがインストールされていることを確認してください
```
yasu@hblamp:~$ sudo gcc --version
```
正確な時間管理
```
yasu@hblamp:~$ sudo timedatectl status
```
expat.hのインストール
```
yasu@hblamp:~/httpd-2.4.54$ sudo wget https://github.com/libexpat/libexpat/releases/download/R_2_4_9/expat-2.4.9.tar.gz

yasu@hblamp:~/httpd-2.4.54$ sudo tar -zxvf expat-2.4.9.tar.gz

yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ ./configure

yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ sudo make

yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ sudo make install

yasu@hblamp:~$ sudo ln -fs /usr/local/lib/libexpat.so.1 /lib
```
httpdのインストール
```
yasu@hblamp:~/httpd-2.4.54$ sudo ./configure

yasu@hblamp:~/httpd-2.4.54$ sudo make

yasu@hblamp:~/httpd-2.4.54$ sudo make install
```
apacheの起動
```
yasu@hblamp:/usr/local/apache2/conf$ vi httpd.conf

yasu@hblamp:/usr/local/apache2/conf$ diff -u httpd.conf original/httpd.conf
--- httpd.conf	2022-10-17 03:56:35.892398287 +0000
+++ original/httpd.conf	2022-10-17 03:44:31.672031277 +0000
@@ -191,7 +191,6 @@
 # If your host doesn't have a registered DNS name, enter its IP address here.
 #
 #ServerName www.example.com:80
-ServerName www.hblamp.com:80

yasu@hblamp:/usr/local/apache2$ sudo ./bin/apachectl start

yasu@hblamp:/usr/local/apache2$ sudo ps auxww | grep httpd
```
opensslのインストール
```
yasu@hblamp:~$ sudo wget  https://www.openssl.org/source/openssl-3.0.5.tar.gz

yasu@hblamp:~$ sudo wget https://www.openssl.org/source/openssl-3.0.5.tar.gz.asc

yasu@hblamp:~$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key 7953AC1FBC3DC8B3B292393ED5E9E43F7DF9EE8C

yasu@hblamp:~$ sudo gpg --verify openssl-3.0.5.tar.gz.asc openssl-3.0.5.tar.gz

yasu@hblamp:~/openssl-3.0.5$ sudo tar -zxvf openssl-3.0.5.tar.gz

yasu@hblamp:~/openssl-3.0.5$ sudo ./config

yasu@hblamp:~/openssl-3.0.5$ sudo make

yasu@hblamp:~/openssl-3.0.5$ sudo make install

yasu@hblamp:/usr/local/ssl$ sudo openssl version
```
apacheの再コンパイル
```
sudo ./configure --with-included-apr --enable-ssl --with-ssl=/usr/local/bin/openssl --enable-mods-shared=all -with-pcre=/usr/local/bin/pcre2-config
  460  sudo make -j2
  461  sudo make install
```
ssl設定
```
yasu@hblamp:/usr/local/ssl/certs$ sudo openssl genrsa -aes128 -out server.key 2048

yasu@hblamp:/usr/local/ssl/certs$ sudo openssl req -new -key server.key -sha256 -out server.csr

yasu@hblamp:/usr/local/ssl/certs$ sudo openssl x509 -in server.csr -days 365 -req -signkey server.key -sha256 -out server.crt

yasu@hblamp:/usr/local/ssl/certs$ sudo cp -a server.key ../private/

yasu@hblamp:~$ ls /usr/local/ssl/
certs  ct_log_list.cnf  ct_log_list.cnf.dist  misc  openssl.cnf  openssl.cnf.dist  private

yasu@hblamp:~$ ls /usr/local/ssl/private/
server.key

yasu@hblamp:~$ ls /usr/local/ssl/certs
server.crt  server.csr  server.key
yasu@hblamp:~$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo diff -u /usr/local/apache2/conf/httpd.conf /usr/local/apache2/conf/original/httpd.conf | grep ^-
--- /usr/local/apache2/conf/httpd.conf	2022-10-28 07:15:26.618764785 +0000
-LoadModule ssl_module modules/mod_ssl.so
-LoadModule socache_shmcb_module modules/mod_socache_shmcb.so
-ServerName www.hblamp.com:80
-Include conf/extra/httpd-ssl.conf
-LoadModule php_module modules/libphp.so
-
-<FilesMatch \.php$>
-    SetHandler application/x-httpd-php
-</FilesMatch>
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo diff -u /usr/local/apache2/conf/extra/httpd-ssl.conf /usr/local/apache2/conf/original/extra/httpd-ssl.conf | grep ^-
--- /usr/local/apache2/conf/extra/httpd-ssl.conf	2022-10-20 06:55:17.090095851 +0000
-#SSLCertificateFile "/usr/local/apache2/conf/server.crt"
-SSLCertificateFile "/usr/local/ssl/certs/server.crt"
-#SSLCertificateKeyFile "/usr/local/apache2/conf/server.key"
-SSLCertificateKeyFile "/usr/local/ssl/private/server.key"
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:~$ ls /usr/local/apache2/modules/ | grep ssl

sudo /usr/local/apache2/bin/apachectl -M | grep ssl

sudo /usr/local/apache2/bin/apachectl configtest

yasu@hblamp:~$ sudo /usr/local/apache2/bin/apachectl start

yasu@hblamp:~$ sudo ps auxww | grep http
```