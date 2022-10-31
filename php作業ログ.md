https://www.php.net/manual/ja/install.unix.apache2.php


```
sudo wget https://www.php.net/distributions/php-8.1.11.tar.gz
sudo wget https://www.php.net/distributions/php-8.1.11.tar.gz.asc
sudo gpg --verify php-8.1.11.tar.gz.asc php-8.1.11.tar.gz

yasu@hblamp:/usr/local$ sudo gpg --verify php-8.1.11.tar.gz.asc php-8.1.11.tar.gz
gpg: Signature made Wed 28 Sep 2022 09:09:33 AM UTC
gpg:                using RSA key F1F692238FBC1666E5A5CCD4199F9DFEF6FFBAFD
gpg: Can't check signature: No public key

yasu@hblamp:/usr/local$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key F1F692238FBC1666E5A5CCD4199F9DFEF6FFBAFD
gpg: key 199F9DFEF6FFBAFD: 2 duplicate signatures removed
gpg: key 199F9DFEF6FFBAFD: public key "Patrick Allaert <patrickallaert@php.net>" imported
gpg: Total number processed: 1
gpg:               imported: 1
yasu@hblamp:/usr/local$

yasu@hblamp:/usr/local$ sudo gpg --verify php-8.1.11.tar.gz.asc php-8.1.11.tar.gz
gpg: Signature made Wed 28 Sep 2022 09:09:33 AM UTC
gpg:                using RSA key F1F692238FBC1666E5A5CCD4199F9DFEF6FFBAFD
gpg: Good signature from "Patrick Allaert <patrickallaert@php.net>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: F1F6 9223 8FBC 1666 E5A5  CCD4 199F 9DFE F6FF BAFD
yasu@hblamp:/usr/local$

sudo tar -xzf php-8.1.11.tar.gz
```
```
yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install libxml2
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
libxml2 is already the newest version (2.9.13+dfsg-1ubuntu0.1).
libxml2 set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 45 not upgraded.
yasu@hblamp:/usr/local/php-8.1.11$

yasu@hblamp:/usr/local/php-8.1.11$ ./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pdo-mysql

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install libxml2-dev

No package 'sqlite3' found

Consider adjusting the PKG_CONFIG_PATH environment variable if you
installed software in a non-standard prefix.

Alternatively, you may set the environment variables SQLITE_CFLAGS
and SQLITE_LIBS to avoid the need to call pkg-config.
See the pkg-config man page for more details.

yasu@hblamp:/usr/local/php-8.1.11$ ./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pdo-mysql --without-sqlite3

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install sqlite3

yasu@hblamp:/usr/local/php-8.1.11$ ./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pdo-mysql

yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install sqlite-devel
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
E: Unable to locate package sqlite-devel
yasu@hblamp:/usr/local/php-8.1.11$

sudo wget https://www.sqlite.org/2022/sqlite-autoconf-3390400.tar.gz

sudo tar zxvf sqlite-autoconf-3370200.tar.gz


yasu@hblamp:/usr/local/sqlite-autoconf-3390400$ sudo sqlite3 --version
3.39.4 2022-09-29 15:55:41 a29f9949895322123f7c38fbe94c649a9d6e6c9cd0c3b41c96d694552f26b309
yasu@hblamp:/usr/local/sqlite-autoconf-3390400$


yasu@hblamp:/usr/local/php-8.1.11$ ./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pdo-mysql


No package 'zlib' found

Consider adjusting the PKG_CONFIG_PATH environment variable if you
installed software in a non-standard prefix.

Alternatively, you may set the environment variables ZLIB_CFLAGS
and ZLIB_LIBS to avoid the need to call pkg-config.
See the pkg-config man page for more details.


yasu@hblamp:/usr/local/php-8.1.11$ sudo apt -y install zlib1g-dev

yasu@hblamp:/usr/local/php-8.1.11$ ./configure --with-apxs2=/usr/local/apache2/bin/apxs --with-pdo-mysql

+--------------------------------------------------------------------+
| License:                                                           |
| This software is subject to the PHP License, available in this     |
| distribution in the file LICENSE. By continuing this installation  |
| process, you are bound by the terms of this license agreement.     |
| If you do not agree with the terms of this license, you must abort |
| the installation process at this point.                            |
+--------------------------------------------------------------------+

Thank you for using PHP.

yasu@hblamp:/usr/local/php-8.1.11$


Generating phar.php
Generating phar.phar
PEAR package PHP_Archive not installed: generated phar will require PHP's phar extension be enabled.
directorytreeiterator.inc
invertedregexiterator.inc
phar.inc
clicommand.inc
pharcommand.inc
directorygraphiterator.inc

Build complete.
Don't forget to run 'make test'.

yasu@hblamp:/usr/local/php-8.1.11$

```
```

1299  sudo make test

=====================================================================
WARNED TEST SUMMARY
---------------------------------------------------------------------
Phar: bug #69958: Segfault in Phar::convertToData on invalid file [ext/phar/tests/bug69958.phpt] (warn: XFAIL section but test passes)
=====================================================================

You may have found a problem in PHP.
This report can be automatically sent to the PHP QA team at
http://qa.php.net/reports and http://news.php.net/php.qa.reports
This gives us a better understanding of PHP's behavior.
If you don't want to send the report immediately you can choose
option "s" to save it.	You can then email it to qa-reports@lists.php.net later.
Do you want to send this report now? [Yns]: No
make: *** [Makefile:211: test] Error 1


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --initialize --user=mysql
2022-10-28T06:24:15.059432Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 2606
2022-10-28T06:24:15.123436Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-28T06:24:15.699960Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-28T06:24:18.260573Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: 3wgYG-dqjm:Z
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

 1512  cd /usr/local/php-8.1.11/
 1513  sudo cp php.ini-development /usr/local/lib/php.ini
 
 
 1549  sudo ln -s /usr/local/php-8.1.11/libs/libphp.so /usr/local/apache2/modules/
 
 
  1519  sudo vi /usr/local/apache2/conf/httpd.conf
 1520  sudo /usr/local/apache2/bin/apachectl restart
 
 yasu@hblamp:~$ sudo /usr/local/apache2/bin/apachectl -M | grep php
 php_module (shared)
yasu@hblamp:~$
```
![スクリーンショット 2022-10-28 16 21 14](https://user-images.githubusercontent.com/2076892/198925952-12a8c363-5d66-4d3e-8bae-db4828954016.png)