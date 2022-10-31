[sample](https://dev.mysql.com/doc/refman/8.0/ja/source-installation.html)
```
一番苦労しました。なにせコンパイルに時間がかかるのと、途中で止まってしまうのに困りました。。make -j2とかせず普通にmakeだけしてなんとかコンパイルできました。
あとは、インストール後に起動しない問題は初期化したdataディレクトリの指定に間違っているのに気づかずにとても長時間かなり迷走しました。。
```

```
yasu@hblamp:/usr/local$ sudo wget https://dev.mysql.com/get/Downloads/MySQL-8.0/mysql-8.0.31.tar.gz

yasu@hblamp:/usr/local$ sudo tar zxvf mysql-8.0.31.tar.gz

yasu@hblamp:/usr/local$ cd mysql-8.0.31

yasu@hblamp:/usr/local/mysql-8.0.31$ sudo mkdir bld

yasu@hblamp:/usr/local/mysql-8.0.31$ cd bld

yasu@hblamp:/usr/local$ sudo apt -y install cmake

sudo apt -y install libncurses5-dev

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo apt -y install pkg-config

sudo cmake ../mysql-src

yasu@hblamp:/usr/local/mysql-8.0.31/mysql-src$ sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/ ..
```
[2.10.1 データディレクトリの初期化](https://dev.mysql.com/doc/refman/8.0/ja/data-directory-initialization.html)
```
sudo bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/my.cnf --initialize-insecure --user=mysql
```
サーバーの起動と確認
```
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo service mysql start

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqladmin version

 1723  sudo mysql -u root --skip-password

mysql> SHOW DATABASES;
```
