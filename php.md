(https://www.php.net/manual/ja/install.unix.apache2.php)

ダウンロードと解凍
```
sudo wget https://www.php.net/distributions/php-8.1.11.tar.gz

sudo wget https://www.php.net/distributions/php-8.1.11.tar.gz.asc

yasu@hblamp:/usr/local$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key F1F692238FBC1666E5A5CCD4199F9DFEF6FFBAFD

yasu@hblamp:/usr/local$ sudo gpg --verify php-8.1.11.tar.gz.asc php-8.1.11.tar.gz

sudo tar -xzf php-8.1.11.tar.gz
```
インストール
```
yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install libxml2

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install libxml2-dev

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install sqlite3

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install sqlite-devel

sudo wget https://www.sqlite.org/2022/sqlite-autoconf-3390400.tar.gz

sudo tar zxvf sqlite-autoconf-3370200.tar.gz

 1288  ./configure
 1289  sudo make
 1290  sudo make install
 1291  sudo sqlite3 --version

sudo apt -y install zlib1g-dev

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install zlib1g-dev

yasu@hblamp:/usr/local/php-8.1.11$ ./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pdo-mysql

sudo make

1299  sudo make test

sudo make install

yasu@hblamp:/usr/local/php-8.1.11$ sudo php -v


 1512  cd /usr/local/php-8.1.11/

 1513  sudo cp php.ini-development /usr/local/lib/php.ini
 
 1549  sudo ln -s /usr/local/php-8.1.11/libs/libphp.so /usr/local/apache2/modules/
```
apache再起動
```
 1519  sudo vi /usr/local/apache2/conf/httpd.conf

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

sudo /usr/local/apache2/bin/apachectl configtest

 1520  sudo /usr/local/apache2/bin/apachectl restart

 yasu@hblamp:~$ sudo /usr/local/apache2/bin/apachectl -M | grep php
 php_module (shared)
yasu@hblamp:~$
```