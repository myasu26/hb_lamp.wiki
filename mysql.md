https://dev.mysql.com/doc/refman/8.0/ja/installing-source-distribution.html

```
yasu@hblamp:/usr/local$ sudo wget https://dev.mysql.com/get/Downloads/MySQL-8.0/mysql-8.0.31.tar.gz
yasu@hblamp:/usr/local$ sudo tar zxvf mysql-8.0.31.tar.gz

yasu@hblamp:/usr/local$ cd mysql-8.0.31
yasu@hblamp:/usr/local/mysql-8.0.31$ sudo mkdir bld
yasu@hblamp:/usr/local/mysql-8.0.31$ cd bld
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cmake ../mysql-src
sudo: cmake: command not found
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local$ sudo apt -y install cmake
```
