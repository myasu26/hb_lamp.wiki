https://httpd.apache.org/docs/current/en/install.html

>Apache HTTP サーバは Apache HTTP サーバダウンロードサイトからダウンロードすることができ、いくつかのミラーサイトもリストアップされています。<br>
>UNIX ライクなシステムで Apache を使うほとんどのユーザは、 ソースバージョンをダウンロードしてコンパイルする方がよいでしょう。<br>
>ビルドプロセス (後述) は簡単で、あなたのニーズに合わせてサーバをカスタマイズすることができます。さらに、バイナリリリースはしばしば最新のソースリリースに対応していません。<br>
>バイナリをダウンロードした場合は、ディストリビューション内のINSTALL.bindistファイルの指示に従います。

>ダウンロードした後、完全で変更されていないバージョンの Apache HTTP サーバを持っていることを確認することが重要です。<br>
>これはダウンロードした tarball を PGP 署名に対してテストすることで達成できます。この方法の詳細はダウンロードページにあり、PGP の使用法を説明した拡張例も利用可能です。

```
yasu@hblamp:~$ sudo wget https://dlcdn.apache.org/httpd/httpd-2.4.54.tar.gz


yasu@hblamp:~$ wget https://downloads.apache.org/httpd/httpd-2.4.54.tar.gz.asc


yasu@hblamp:~$ sudo gpg --verify httpd-2.4.54.tar.gz.asc httpd-2.4.54.tar.gz
gpg: Signature made Mon 06 Jun 2022 02:23:05 PM UTC
gpg:                using RSA key 26F51EF9A82F4ACB43F1903ED377C9E7D1944C66
gpg: Can't check signature: No public key
yasu@hblamp:~$

yasu@hblamp:~$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key 26F51EF9A82F4ACB43F1903ED377C9E7D1944C66
gpg: /root/.gnupg/trustdb.gpg: trustdb created
gpg: key D377C9E7D1944C66: public key "Stefan Eissing (icing) <stefan@eissing.org>" imported
gpg: Total number processed: 1
gpg:               imported: 1
yasu@hblamp:~$


yasu@hblamp:~$ sudo gpg --verify httpd-2.4.54.tar.gz.asc httpd-2.4.54.tar.gz
gpg: Signature made Mon 06 Jun 2022 02:23:05 PM UTC
gpg:                using RSA key 26F51EF9A82F4ACB43F1903ED377C9E7D1944C66
gpg: Good signature from "Stefan Eissing (icing) <stefan@eissing.org>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 26F5 1EF9 A82F 4ACB 43F1  903E D377 C9E7 D194 4C66
yasu@hblamp:~$


yasu@hblamp:~$ sudo tar -zxvf httpd-2.4.54.tar.gz


yasu@hblamp:~$ ls -la | egrep -i httpd
drwxr-xr-x 12  504 staff    4096 Jun  6 14:22 httpd-2.4.54
-rw-r--r--  1 root root  9743277 Jun  8 08:42 httpd-2.4.54.tar.gz
yasu@hblamp:~$
```

>APR と APR-Util が既にシステムにインストールされていることを確認してください。<br>
>そうでない場合、またはシステムが提供するバージョンを使用しないことを望む場合、APR と APR-Util の両方の最新バージョンを Apache APR からダウンロードし、<br>
>それらを /httpd_source_tree_root/srclib/apr と /httpd_source_tree_root/srclib/apr-util に展開し <br>
>(ディレクトリ名がバージョン番号を持っていないことを確認してください、例えば、APR の配布物は /httpd_source_tree_root/srclib/apr/ になければいけません)、<br>
> .NET Framework を使ってください。 /configure の --with-included-apr オプションを使用します。<br>
>プラットフォームによっては、インストールした APR と APR-Util のコピーに対して httpd がビルドできるように、対応する -dev パッケージをインストールしなければならないかもしれません。

```
yasu@hblamp:~$ wget https://dlcdn.apache.org//apr/apr-1.7.0.tar.gz
yasu@hblamp:~$ wget https://www.apache.org/dist/apr/apr-1.7.0.tar.gz.asc

yasu@hblamp:~$ sudo gpg --verify apr-1.7.0.tar.gz.asc apr-1.7.0.tar.gz
[sudo] password for yasu:
gpg: Signature made Mon 01 Apr 2019 05:56:25 PM UTC
gpg:                using RSA key 1E1F909911C78735
gpg: Can't check signature: No public key

yasu@hblamp:~$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key 1E1F909911C78735
gpg: key 193F180AB55D9977: 4 duplicate signatures removed
gpg: key 193F180AB55D9977: 4 signatures reordered
gpg: key 193F180AB55D9977: public key "William A. Rowe, Jr. <wrowe@rowe-clan.net>" imported
gpg: Total number processed: 1
gpg:               imported: 1

yasu@hblamp:~$ sudo gpg --verify apr-1.7.0.tar.gz.asc apr-1.7.0.tar.gz
gpg: Signature made Mon 01 Apr 2019 05:56:25 PM UTC
gpg:                using RSA key 1E1F909911C78735
gpg: Good signature from "William A. Rowe, Jr. <wrowe@rowe-clan.net>" [unknown]
gpg:                 aka "William A. Rowe, Jr. <wrowe@apache.org>" [unknown]
gpg:                 aka "William A. Rowe, Jr. <wrowe@vmware.com>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: B1B9 6F45 DFBD CCF9 7401  9235 193F 180A B55D 9977
     Subkey fingerprint: 41E0 4A4F 57D8 2401 C81F  4FED 1E1F 9099 11C7 8735
yasu@hblamp:~$

yasu@hblamp:~$ sudo tar -zxvf apr-1.7.0.tar.gz
yasu@hblamp:~$ sudo mv apr-1.7.0 httpd-2.4.54/srclib/apr


yasu@hblamp:~$ wget https://dlcdn.apache.org//apr/apr-util-1.6.1.tar.gz

yasu@hblamp:~$ wget https://www.apache.org/dist/apr/apr-util-1.6.1.tar.gz.asc

yasu@hblamp:~$ sudo gpg --verify apr-util-1.6.1.tar.gz.asc apr-util-1.6.1.tar.gz
gpg: Signature made Wed 18 Oct 2017 02:51:43 PM UTC
gpg:                using RSA key 8EFB19629088F565
gpg: Good signature from "William A. Rowe, Jr. <wrowe@rowe-clan.net>" [unknown]
gpg:                 aka "William A. Rowe, Jr. <wrowe@apache.org>" [unknown]
gpg:                 aka "William A. Rowe, Jr. <wrowe@vmware.com>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: B1B9 6F45 DFBD CCF9 7401  9235 193F 180A B55D 9977
     Subkey fingerprint: 9184 9C3D E086 0ACA 7A90  D3E2 8EFB 1962 9088 F565
yasu@hblamp:~$

yasu@hblamp:~$ sudo tar -zxvf apr-util-1.6.1.tar.gz

yasu@hblamp:~$ sudo mv apr-util-1.6.1 httpd-2.4.54/srclib/apr-util

yasu@hblamp:~$ sudo ls -la httpd-2.4.54/srclib
total 20
drwxr-xr-x  4  504 staff 4096 Oct 13 04:09 .
drwxr-xr-x 12  504 staff 4096 Jun  6 14:22 ..
drwxr-xr-x 27 yasu yasu  4096 Apr  1  2019 apr
drwxr-xr-x 20 1001  1001 4096 Oct 18  2017 apr-util
-rw-r--r--  1  504 staff  121 Feb 11  2005 Makefile.in
yasu@hblamp:~$
```

>Perl-Compatible Regular Expressions Library (PCRE) (日本語)<br>
>このライブラリは必要ですが、現在では httpd にバンドルされていません。<br>
>http://www.pcre.org からソースコードをダウンロードするか、Port または Package をインストールしてください。<br>
>ビルドシステムが PCRE ビルドによってインストールされた pcre-config スクリプトを見つけられない場合、 --with-pcre パラメータを使用してスクリプトを指定してください。<br>
>プラットフォームによっては、インストールした PCRE に対して httpd がビルドできるように、対応する -dev パッケージをインストールしなければならない場合があります。<br>

```
yasu@hblamp:~$ wget https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.39/pcre2-10.39.tar.gz

yasu@hblamp:~$ sudo tar -zxvf pcre2-10.39.tar.gz

yasu@hblamp:~$ cd pcre2-10.39
yasu@hblamp:~/pcre2-10.39$

yasu@hblamp:~/pcre2-10.39$ sudo make
sudo: make: command not found
yasu@hblamp:~/pcre2-10.39$

yasu@hblamp:~/pcre2-10.39$ sudo apt update

yasu@hblamp:~/pcre2-10.39$ sudo apt -y install make

yasu@hblamp:~/pcre2-10.39$ sudo apt list -a make
Listing... Done
make/jammy,now 4.3-4.1build1 amd64 [installed]

yasu@hblamp:~/pcre2-10.39$

yasu@hblamp:~/pcre2-10.39$ sudo make -version
GNU Make 4.3
Built for x86_64-pc-linux-gnu
Copyright (C) 1988-2020 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
yasu@hblamp:~/pcre2-10.39$

yasu@hblamp:~/pcre2-10.39$ sudo ./configure
checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a race-free mkdir -p... /usr/bin/mkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking whether make supports nested variables... (cached) yes
checking for gcc... no
checking for cc... no
checking for cl.exe... no
checking for clang... no
configure: error: in `/home/yasu/pcre2-10.39':
configure: error: no acceptable C compiler found in $PATH
See `config.log' for more details
yasu@hblamp:~/pcre2-10.39$

yasu@hblamp:~/pcre2-10.39$ sudo apt install gcc

yasu@hblamp:~/pcre2-10.39$ sudo ./configure

yasu@hblamp:~/pcre2-10.39$ sudo make

yasu@hblamp:~/pcre2-10.39$ sudo make install

yasu@hblamp:~/pcre2-10.39$ sudo pcre2test -C
pcre2test: error while loading shared libraries: libpcre2-posix.so.3: cannot open shared object file: No such file or directory
yasu@hblamp:~/pcre2-10.39$ sudo find / -name libpcre2-posix.so.*
/home/yasu/pcre2-10.39/.libs/libpcre2-posix.so.3.0.1T
/home/yasu/pcre2-10.39/.libs/libpcre2-posix.so.3.0.1
/home/yasu/pcre2-10.39/.libs/libpcre2-posix.so.3
/usr/local/lib/libpcre2-posix.so.3.0.1
/usr/local/lib/libpcre2-posix.so.3
yasu@hblamp:~/pcre2-10.39$

yasu@hblamp:~$ sudo ln -fs /usr/local/lib/libpcre2-posix.so.3 /lib

yasu@hblamp:~$ ls /lib | grep posix
libpcre2-posix.so.3
yasu@hblamp:~$

yasu@hblamp:~$ sudo pcre2test -C
PCRE2 version 10.39 2021-10-29
Compiled with
  8-bit support
  16-bit support
  32-bit support
  UTF and UCP support (Unicode version 14.0.0)
  Just-in-time compiler support: x86 64bit (little endian + unaligned)
  Default newline sequence is LF
  \R matches all Unicode newlines
  \C is supported
  Internal link size = 2
  Parentheses nest limit = 250
  Default heap limit = 20000000 kibibytes
  Default match limit = 10000000
  Default depth limit = 10000000
  pcre2test has neither libreadline nor libedit support
yasu@hblamp:~$

yasu@hblamp:~$ sudo ldconfig -p | grep /usr/local/lib
	libpcre2-8.so.0 (libc6,x86-64) => /usr/local/lib/libpcre2-8.so.0
	libpcre2-8.so (libc6,x86-64) => /usr/local/lib/libpcre2-8.so
	libpcre2-posix.so.3 (libc6,x86-64) => /usr/local/lib/libpcre2-posix.so.3
	libpcre2-posix.so (libc6,x86-64) => /usr/local/lib/libpcre2-posix.so
yasu@hblamp:~$

```

>ディスクの空き容量<br>
>少なくとも 50 MB の一時的な空きディスクスペースがあることを確認してください。インストール後、サーバーは約10MBのディスクスペースを占有しています。<br>
>実際に必要なディスク容量は、選択した設定オプション、サードパーティモジュール、そしてもちろん、サーバー上にあるウェブサイトやサイトのサイズによって大きく異なります。<br>
```
yasu@hblamp:~$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              389M  1.6M  388M   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   24G  6.9G   16G  31% /
tmpfs                              1.9G     0  1.9G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/sda2                          2.0G  127M  1.7G   7% /boot
tmpfs                              389M  4.0K  389M   1% /run/user/1000
yasu@hblamp:~$
```

>ANSI-Cコンパイラとビルドシステム<br>
>ANSI-Cコンパイラーがインストールされていることを確認してください。Free Software Foundation (FSF) の GNU C compiler (GCC) をお勧めします。<br>
>GCCがない場合は、少なくともベンダーのコンパイラがANSIに準拠していることを確認してください。また、PATHにはmakeのような基本的なビルドツールが含まれている必要があります。<br>
```
yasu@hblamp:~$ sudo gcc --version
gcc (Ubuntu 11.2.0-19ubuntu1) 11.2.0
Copyright (C) 2021 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

yasu@hblamp:~$
```
>正確な時間管理<br>
>HTTPプロトコルの要素は、一日の時間として表現されます。そこで、あなたのシステムに何らかの時刻同期機能を設定することを検討する必要があります。<br>
>通常、この目的のためには、ネットワークタイムプロトコル(NTP)をベースとしたntpdateやxntpdプログラムが使用されます。<br>
>NTPソフトウェアとパブリックタイムサーバーについての詳細は、NTPホームページをご覧ください。<br>
```
yasu@hblamp:~$ sudo timedatectl status
               Local time: Fri 2022-10-14 06:49:16 UTC
           Universal time: Fri 2022-10-14 06:49:16 UTC
                 RTC time: Fri 2022-10-14 06:49:16
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
yasu@hblamp:~$
```
>Perl 5 [オプション] (英語)<br>
>apxs や dbmmanage などのサポートスクリプト（Perl で書かれています）には Perl 5 インタプリタが必要です（バージョン 5.003 以降で十分です）。<br>
>configure スクリプトで Perl 5 インタプリタが見つからない場合、該当するサポートスクリプトを使用することはできません。もちろん、Apache httpd のビルドと使用は可能です。

```
yasu@hblamp:~/httpd-2.4.54$ pwd
/home/yasu/httpd-2.4.54
yasu@hblamp:~/httpd-2.4.54$

yasu@hblamp:~/httpd-2.4.54$ sudo ./configure

configure: summary of build options:

    Server Version: 2.4.54
    Install prefix: /usr/local/apache2
    C compiler:     gcc
    CFLAGS:          -g -O2
    CPPFLAGS:        -DLINUX -D_REENTRANT -D_GNU_SOURCE
    LDFLAGS:
    LIBS:
    C preprocessor: gcc -E

yasu@hblamp:~/httpd-2.4.54$


yasu@hblamp:~/httpd-2.4.54$ sudo make


/bin/bash /home/yasu/httpd-2.4.54/srclib/apr/libtool --silent --mode=compile gcc -g -O2   -DHAVE_CONFIG_H  -DLINUX -D_REENTRANT -D_GNU_SOURCE   -I/home/yasu/httpd-2.4.54/srclib/apr-util/include -I/home/yasu/httpd-2.4.54/srclib/apr-util/include/private  -I/home/yasu/httpd-2.4.54/srclib/apr/include    -o xml/apr_xml.lo -c xml/apr_xml.c && touch xml/apr_xml.lo
xml/apr_xml.c:35:10: fatal error: expat.h: No such file or directory
   35 | #include <expat.h>
      |          ^~~~~~~~~
compilation terminated.
make[3]: *** [/home/yasu/httpd-2.4.54/srclib/apr-util/build/rules.mk:206: xml/apr_xml.lo] Error 1
make[3]: Leaving directory '/home/yasu/httpd-2.4.54/srclib/apr-util'
make[2]: *** [/home/yasu/httpd-2.4.54/srclib/apr-util/build/rules.mk:118: all-recursive] Error 1
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/srclib/apr-util'
make[1]: *** [/home/yasu/httpd-2.4.54/build/rules.mk:75: all-recursive] Error 1
make[1]: Leaving directory '/home/yasu/httpd-2.4.54/srclib'
make: *** [/home/yasu/httpd-2.4.54/build/rules.mk:75: all-recursive] Error 1
yasu@hblamp:~/httpd-2.4.54$


yasu@hblamp:~/httpd-2.4.54$ sudo find / -name expat.h
yasu@hblamp:~/httpd-2.4.54$


yasu@hblamp:~/httpd-2.4.54$ sudo wget https://github.com/libexpat/libexpat/releases/download/R_2_4_9/expat-2.4.9.tar.gz

yasu@hblamp:~/httpd-2.4.54$ sudo tar -zxvf expat-2.4.9.tar.gz

yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ ./configure


Automake flags (can be overridden by user flags):
  AM_CPPFLAGS: -DXML_ENABLE_VISIBILITY=1
    AM_CFLAGS: -Wall -Wextra -fexceptions -fno-strict-aliasing -Wmissing-prototypes -Wstrict-prototypes -pedantic -Wduplicated-cond -Wduplicated-branches -Wlogical-op -Wrestrict -Wnull-dereference -Wjump-misses-init -Wdouble-promotion -Wshadow -Wformat=2 -Wno-pedantic-ms-format -Wmisleading-indentation -fvisibility=hidden
  AM_CXXFLAGS:
   AM_LDFLAGS: -fno-strict-aliasing

User flags (override Automake flags on conflict):
     CPPFLAGS:
       CFLAGS: -g -O2
     CXXFLAGS:
      LDFLAGS:



yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ sudo make
mv -f .deps/xmlwf-unixfilemap.Tpo .deps/xmlwf-unixfilemap.Po
/bin/bash ../libtool  --tag=CC   --mode=link gcc -Wall -Wextra -fexceptions -fno-strict-aliasing -Wmissing-prototypes -Wstrict-prototypes -pedantic -Wduplicated-cond -Wduplicated-branches -Wlogical-op -Wrestrict -Wnull-dereference -Wjump-misses-init -Wdouble-promotion -Wshadow -Wformat=2 -Wno-pedantic-ms-format -Wmisleading-indentation -fvisibility=hidden -g -O2 -fno-strict-aliasing -lm   -o xmlwf xmlwf-xmlwf.o xmlwf-xmlfile.o xmlwf-codepage.o xmlwf-unixfilemap.o ../lib/libexpat.la
libtool: link: gcc -Wall -Wextra -fexceptions -fno-strict-aliasing -Wmissing-prototypes -Wstrict-prototypes -pedantic -Wduplicated-cond -Wduplicated-branches -Wlogical-op -Wrestrict -Wnull-dereference -Wjump-misses-init -Wdouble-promotion -Wshadow -Wformat=2 -Wno-pedantic-ms-format -Wmisleading-indentation -fvisibility=hidden -g -O2 -fno-strict-aliasing -o .libs/xmlwf xmlwf-xmlwf.o xmlwf-xmlfile.o xmlwf-codepage.o xmlwf-unixfilemap.o  ../lib/.libs/libexpat.so -lm
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9/xmlwf'
Making all in doc
make[2]: Entering directory '/home/yasu/httpd-2.4.54/expat-2.4.9/doc'
make[2]: Nothing to be done for 'all'.
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9/doc'
make[2]: Entering directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[1]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9'

make[1]: Entering directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[2]: Entering directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[2]: Nothing to be done for 'install-exec-am'.
 /usr/bin/mkdir -p '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/install -c -m 644 cmake/autotools/expat.cmake '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/mkdir -p '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/install -c -m 644 cmake/autotools/expat-config-version.cmake cmake/autotools/expat-noconfig.cmake cmake/expat-config.cmake '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/mkdir -p '/usr/local/lib/pkgconfig'
 /usr/bin/install -c -m 644 expat.pc '/usr/local/lib/pkgconfig'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[1]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9'


yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ sudo make install
make[2]: Entering directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[2]: Nothing to be done for 'install-exec-am'.
 /usr/bin/mkdir -p '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/install -c -m 644 cmake/autotools/expat.cmake '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/mkdir -p '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/install -c -m 644 cmake/autotools/expat-config-version.cmake cmake/autotools/expat-noconfig.cmake cmake/expat-config.cmake '/usr/local/lib/cmake/expat-2.4.9'
 /usr/bin/mkdir -p '/usr/local/lib/pkgconfig'
 /usr/bin/install -c -m 644 expat.pc '/usr/local/lib/pkgconfig'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9'
make[1]: Leaving directory '/home/yasu/httpd-2.4.54/expat-2.4.9'


yasu@hblamp:~/httpd-2.4.54$ sudo make
/home/yasu/httpd-2.4.54/srclib/apr/libtool --silent --mode=compile gcc  -g -O2      -DLINUX -D_REENTRANT -D_GNU_SOURCE     -I. -I/home/yasu/httpd-2.4.54/os/unix -I/home/yasu/httpd-2.4.54/include -I/home/yasu/httpd-2.4.54/srclib/apr/include -I/home/yasu/httpd-2.4.54/srclib/apr-util/include -I/usr/local/include -I/home/yasu/httpd-2.4.54/modules/aaa -I/home/yasu/httpd-2.4.54/modules/cache -I/home/yasu/httpd-2.4.54/modules/core -I/home/yasu/httpd-2.4.54/modules/database -I/home/yasu/httpd-2.4.54/modules/filters -I/home/yasu/httpd-2.4.54/modules/ldap -I/home/yasu/httpd-2.4.54/modules/loggers -I/home/yasu/httpd-2.4.54/modules/lua -I/home/yasu/httpd-2.4.54/modules/proxy -I/home/yasu/httpd-2.4.54/modules/http2 -I/home/yasu/httpd-2.4.54/modules/session -I/home/yasu/httpd-2.4.54/modules/ssl -I/home/yasu/httpd-2.4.54/modules/test -I/home/yasu/httpd-2.4.54/server -I/home/yasu/httpd-2.4.54/modules/md -I/home/yasu/httpd-2.4.54/modules/arch/unix -I/home/yasu/httpd-2.4.54/modules/dav/main -I/home/yasu/httpd-2.4.54/modules/generators -I/home/yasu/httpd-2.4.54/modules/mappers  -prefer-non-pic -static -c passwd_common.c && touch passwd_common.lo
/home/yasu/httpd-2.4.54/srclib/apr/libtool --silent --mode=link gcc  -g -O2         -o htpasswd  htpasswd.lo passwd_common.lo       /home/yasu/httpd-2.4.54/srclib/apr-util/libaprutil-1.la /home/yasu/httpd-2.4.54/srclib/apr/libapr-1.la -lcrypt -lpthread -lcrypt
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_GetErrorCode'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_SetEntityDeclHandler'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_ParserCreate'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_SetCharacterDataHandler'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_ParserFree'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_SetUserData'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_StopParser'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_Parse'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_ErrorString'
/usr/bin/ld: /home/yasu/httpd-2.4.54/srclib/apr-util/.libs/libaprutil-1.so: undefined reference to `XML_SetElementHandler'
collect2: error: ld returned 1 exit status
make[2]: *** [Makefile:48: htpasswd] Error 1
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/support'
make[1]: *** [/home/yasu/httpd-2.4.54/build/rules.mk:75: all-recursive] Error 1
make[1]: Leaving directory '/home/yasu/httpd-2.4.54/support'
make: *** [/home/yasu/httpd-2.4.54/build/rules.mk:75: all-recursive] Error 1
yasu@hblamp:~/httpd-2.4.54$






yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$ sudo ls /home/yasu/httpd-2.4.54/expat-2.4.9/lib
ascii.h		  iasciitab.h	      libexpatinternal.la  Makefile.in	winconfig.h  xmlrole.c	 xmltok.c	xmltok.lo
asciitab.h	  internal.h	      libexpat.la	   nametab.h	xmlparse.c   xmlrole.h	 xmltok.h	xmltok_ns.c
expat_external.h  latin1tab.h	      Makefile		   siphash.h	xmlparse.lo  xmlrole.lo  xmltok_impl.c	xmltok.o
expat.h		  libexpat.def.cmake  Makefile.am	   utf8tab.h	xmlparse.o   xmlrole.o	 xmltok_impl.h
yasu@hblamp:~/httpd-2.4.54/expat-2.4.9$

yasu@hblamp:~$ sudo ln -fs /usr/local/lib/libexpat.so.1 /lib
yasu@hblamp:~$ sudo ls -l /usr/lib | grep ex
lrwxrwxrwx  1 root root     28 Oct 17 03:34 libexpat.so.1 -> /usr/local/lib/libexpat.so.1
yasu@hblamp:~$

yasu@hblamp:~/httpd-2.4.54$ sudo make


yasu@hblamp:~/httpd-2.4.54$ sudo ./configure

config.status: executing default commands
configure: summary of build options:

    Server Version: 2.4.54
    Install prefix: /usr/local/apache2
    C compiler:     gcc
    CFLAGS:          -g -O2
    CPPFLAGS:        -DLINUX -D_REENTRANT -D_GNU_SOURCE
    LDFLAGS:
    LIBS:
    C preprocessor: gcc -E

yasu@hblamp:~/httpd-2.4.54$



yasu@hblamp:~/httpd-2.4.54$ sudo make
Building shared: mod_vhost_alias.la mod_negotiation.la mod_dir.la mod_actions.la mod_speling.la mod_userdir.la mod_alias.la mod_rewrite.la
make[4]: Entering directory '/home/yasu/httpd-2.4.54/modules/mappers'
make[4]: Nothing to be done for 'local-shared-build'.
make[4]: Leaving directory '/home/yasu/httpd-2.4.54/modules/mappers'
make[3]: Leaving directory '/home/yasu/httpd-2.4.54/modules/mappers'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/modules'
make[2]: Entering directory '/home/yasu/httpd-2.4.54/support'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/support'

make[1]: Leaving directory '/home/yasu/httpd-2.4.54'
yasu@hblamp:~/httpd-2.4.54$


yasu@hblamp:~/httpd-2.4.54$ sudo make install
Installing CGIs
mkdir /usr/local/apache2/cgi-bin
Installing header files
Installing build system files
Installing man pages and online manual
mkdir /usr/local/apache2/man
mkdir /usr/local/apache2/man/man1
mkdir /usr/local/apache2/man/man8
mkdir /usr/local/apache2/manual
make[1]: Leaving directory '/home/yasu/httpd-2.4.54'
yasu@hblamp:~/httpd-2.4.54$

yasu@hblamp:/usr/local/apache2$ sudo ./bin/httpd -t
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Syntax OK

yasu@hblamp:/usr/local/apache2$ sudo ./bin/apachectl -t
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Syntax OK
yasu@hblamp:/usr/local/apache2$

yasu@hblamp:/usr/local/apache2$ sudo ./bin/apachectl start
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
yasu@hblamp:/usr/local/apache2$

yasu@hblamp:/usr/local/apache2/conf$ diff -u httpd.conf original/httpd.conf
yasu@hblamp:/usr/local/apache2/conf$ vi httpd.conf

yasu@hblamp:/usr/local/apache2/conf$ diff -u httpd.conf original/httpd.conf
--- httpd.conf	2022-10-17 03:56:35.892398287 +0000
+++ original/httpd.conf	2022-10-17 03:44:31.672031277 +0000
@@ -191,7 +191,6 @@
 # If your host doesn't have a registered DNS name, enter its IP address here.
 #
 #ServerName www.example.com:80
-ServerName www.hblamp.com:80

 #
 # Deny access to the entirety of your server's filesystem. You must
yasu@hblamp:/usr/local/apache2/conf$

yasu@hblamp:/usr/local/apache2$ sudo ./bin/apachectl start
httpd (pid 52968) already running
yasu@hblamp:/usr/local/apache2$

yasu@hblamp:/usr/local/apache2$ sudo ps auxww | grep httpd
root       52968  0.0  0.0   6028  3872 ?        Ss   03:52   0:00 /usr/local/apache2/bin/httpd -k start
daemon     52969  0.0  0.1 752044  4188 ?        Sl   03:52   0:00 /usr/local/apache2/bin/httpd -k start
daemon     52970  0.0  0.1 752044  4188 ?        Sl   03:52   0:00 /usr/local/apache2/bin/httpd -k start
daemon     52971  0.0  0.1 752044  4180 ?        Sl   03:52   0:00 /usr/local/apache2/bin/httpd -k start
yasu       53097  0.0  0.0   6476  2308 pts/0    S+   03:57   0:00 grep --color=auto httpd
yasu@hblamp:/usr/local/apache2$
```

![スクリーンショット 2022-10-17 12 58 14](https://user-images.githubusercontent.com/2076892/196095203-bcff563d-5f4a-46dd-ba8d-8e1c9e76e633.png)



```
yasu@hblamp:~$ sudo wget  https://www.openssl.org/source/openssl-3.0.5.tar.gz

yasu@hblamp:~$ sudo wget https://www.openssl.org/source/openssl-3.0.5.tar.gz.asc


yasu@hblamp:~$ sudo gpg --verify openssl-3.0.5.tar.gz.asc openssl-3.0.5.tar.gz
gpg: Signature made Tue 05 Jul 2022 08:57:31 AM UTC
gpg:                using RSA key 7953AC1FBC3DC8B3B292393ED5E9E43F7DF9EE8C
gpg:                issuer "levitte@openssl.org"
gpg: Can't check signature: No public key
yasu@hblamp:~

yasu@hblamp:~$ sudo gpg --keyserver pgpkeys.mit.edu --recv-key 7953AC1FBC3DC8B3B292393ED5E9E43F7DF9EE8C

gpg: key D5E9E43F7DF9EE8C: public key "Richard Levitte <richard@levitte.org>" imported
gpg: Total number processed: 1
gpg:               imported: 1
yasu@hblamp:~$ sudo gpg --verify openssl-3.0.5.tar.gz.asc openssl-3.0.5.tar.gz
gpg: Signature made Tue 05 Jul 2022 08:57:31 AM UTC
gpg:                using RSA key 7953AC1FBC3DC8B3B292393ED5E9E43F7DF9EE8C
gpg:                issuer "levitte@openssl.org"
gpg: Good signature from "Richard Levitte <richard@levitte.org>" [unknown]
gpg:                 aka "Richard Levitte <levitte@lp.se>" [unknown]
gpg:                 aka "Richard Levitte <levitte@openssl.org>" [unknown]
gpg:                 aka "Richard Levitte <richard@openssl.com>" [unknown]
gpg:                 aka "Richard Levitte <richard@opensslfoundation.com>" [unknown]
gpg:                 aka "Richard Levitte <richard@opensslfoundation.org>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 7953 AC1F BC3D C8B3 B292  393E D5E9 E43F 7DF9 EE8C
yasu@hblamp:~$




yasu@hblamp:~/openssl-3.0.5$ sudo tar -zxvf openssl-3.0.5.tar.gz

yasu@hblamp:~/openssl-3.0.5$ sudo ./configure
sudo: ./configure: command not found
yasu@hblamp:~/openssl-3.0.5$ sudo ./config
Configuring OpenSSL version 3.0.5 for target linux-x86_64
Using os-specific seed configuration
Created configdata.pm
Running configdata.pm
Created Makefile.in
Created Makefile
Created include/openssl/configuration.h

**********************************************************************
***                                                                ***
***   OpenSSL has been successfully configured                     ***
***                                                                ***
***   If you encounter a problem while building, please open an    ***
***   issue on GitHub <https://github.com/openssl/openssl/issues>  ***
***   and include the output from the following command:           ***
***                                                                ***
***       perl configdata.pm --dump                                ***
***                                                                ***
***   (If you are new to OpenSSL, you might want to consult the    ***
***   'Troubleshooting' section in the INSTALL.md file first)      ***
***                                                                ***
**********************************************************************
yasu@hblamp:~/openssl-3.0.5$

yasu@hblamp:~/openssl-3.0.5$ sudo make

yasu@hblamp:~/openssl-3.0.5$ sudo make install



yasu@hblamp:~/httpd-2.4.54$ sudo  /usr/local/apache2/bin/httpd -l
Compiled in modules:
  core.c
  mod_so.c
  http_core.c
  event.c
yasu@hblamp:~/httpd-2.4.54$


ServerName localhost:80

yasu@hblamp:~/httpd-2.4.54$ /usr/local/apache2/bin/httpd -M
Loaded Modules:
 core_module (static)
 so_module (static)
 http_module (static)
 mpm_event_module (static)
 authn_file_module (shared)
 authn_core_module (shared)
 authz_host_module (shared)
 authz_groupfile_module (shared)
 authz_user_module (shared)
 authz_core_module (shared)
 access_compat_module (shared)
 auth_basic_module (shared)
 reqtimeout_module (shared)
 filter_module (shared)
 mime_module (shared)
 log_config_module (shared)
 env_module (shared)
 headers_module (shared)
 setenvif_module (shared)
 version_module (shared)
 unixd_module (shared)
 status_module (shared)
 autoindex_module (shared)
 dir_module (shared)
 alias_module (shared)
yasu@hblamp:~/httpd-2.4.54$


yasu@hblamp:~/httpd-2.4.54$ sudo ./configure --with-included-apr --enable-ssl --with-ssl=/usr/local/ssl --enable-mods-shared=all

./configure --with-included-apr --enable-ssl --with-ssl=/usr/local/bin/openssl --enable-mods-shared=all -with-pcre=/usr/local/bin/pcre2-config CPPFLAGS="-I/usr/local/expat/include" LDFLAGS="-L/usr/local/expat/lib"


LoadModule ssl_module modules/mod_ssl.so
LoadModule socache_shmcb_module modules/mod_socache_shmcb.so


./configure --with-included-apr --enable-mods-shared=all -with-pcre=/usr/local/pcre/bin/pcre2-config CPPFLAGS="-I/usr/local/expat/include" LDFLAGS="-L/usr/local/expat/lib"


[root@localhost ~]# ls /usr/local/apache2/conf/extra/
httpd-autoindex.conf  httpd-info.conf       httpd-mpm.conf                 httpd-userdir.conf
httpd-dav.conf        httpd-languages.conf  httpd-multilang-errordoc.conf  httpd-vhosts.conf
httpd-default.conf    httpd-manual.conf     httpd-ssl.conf                 proxy-html.conf
[root@localhost ~]#



/usr/local/bin/openssl --with-pcre=/root/pcre2-10.39/pcre-config

--with-pcre=/root/pcre2-10.39/pcre-config

configure: summary of build options:

    Server Version: 2.4.54
    Install prefix: /usr/local/apache2
    C compiler:     gcc
    CFLAGS:          -g -O2
    CPPFLAGS:        -DLINUX -D_REENTRANT -D_GNU_SOURCE
    LDFLAGS:
    LIBS:
    C preprocessor: gcc -E

root@hblamp:/home/yasu/httpd-2.4.54#

yasu@hblamp:~/httpd-2.4.54$

yasu@hblamp:~/httpd-2.4.54$ sudo make clean
yasu@hblamp:~/httpd-2.4.54$ sudo make
apache2/modules -module -avoid-version  mod_rewrite.lo
ar: `u' modifier ignored since `D' is the default (see `U')
make[4]: Leaving directory '/home/yasu/httpd-2.4.54/modules/mappers'
make[3]: Leaving directory '/home/yasu/httpd-2.4.54/modules/mappers'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/modules'
make[2]: Entering directory '/home/yasu/httpd-2.4.54/support'
make[2]: Leaving directory '/home/yasu/httpd-2.4.54/support'

make[1]: Leaving directory '/home/yasu/httpd-2.4.54'
yasu@hblamp:~/httpd-2.4.54$



yasu@hblamp:~/httpd-2.4.54$ sudo make install
Installing configuration files
[PRESERVING EXISTING HTDOCS SUBDIR: /usr/local/apache2/htdocs]
[PRESERVING EXISTING ERROR SUBDIR: /usr/local/apache2/error]
[PRESERVING EXISTING ICONS SUBDIR: /usr/local/apache2/icons]
[PRESERVING EXISTING CGI SUBDIR: /usr/local/apache2/cgi-bin]
Installing header files
Installing build system files
Installing man pages and online manual
make[1]: Leaving directory '/home/yasu/httpd-2.4.54'
root@hblamp:/home/yasu/httpd-2.4.54#


yasu@hblamp:/usr/local/ssl$ sudo openssl version
OpenSSL 3.0.5 5 Jul 2022 (Library: OpenSSL 3.0.2 15 Mar 2022)
yasu@hblamp:/usr/local/ssl$


yasu@hblamp:/usr/local/ssl/certs$ sudo openssl genrsa -aes128 -out server.key 2048
yasu@hblamp:/usr/local/ssl/certs$ sudo openssl req -new -key server.key -sha256 -out server.csr
yasu@hblamp:/usr/local/ssl/certs$ sudo openssl x509 -in server.csr -days 365 -req -signkey server.key -sha256 -out server.crt

yasu@hblamp:/usr/local/ssl/certs$ sudo cp -a server.key ../private/



yasu@hblamp:~$ ls /usr/local/apache2/modules/ | grep ssl
mod_ssl.so
yasu@hblamp:~


yasu@hblamp:~$ ls /usr/local/ssl/private/
server.key
yasu@hblamp:~$ ls /usr/local/ssl/carts
ls: cannot access '/usr/local/ssl/carts': No such file or directory
yasu@hblamp:~$ ls /usr/local/ssl/
certs  ct_log_list.cnf  ct_log_list.cnf.dist  misc  openssl.cnf  openssl.cnf.dist  private
yasu@hblamp:~$ ls /usr/local/ssl/certs
server.crt  server.csr  server.key
yasu@hblamp:~$



sudo ./configure --with-included-apr --enable-ssl --with-ssl=/usr/local/bin/openssl --enable-mods-shared=all -with-pcre=/usr/local/bin/pcre2-config
  460  sudo make -j2
  461  sudo make install
  
  



yasu@hblamp:~$ ls /usr/local/ssl/private/
server.key
yasu@hblamp:~$ ls /usr/local/ssl/
certs  ct_log_list.cnf  ct_log_list.cnf.dist  misc  openssl.cnf  openssl.cnf.dist  private
yasu@hblamp:~$ ls /usr/local/ssl/certs
server.crt  server.csr  server.key
yasu@hblamp:~$


sudo vi /usr/local/apache2/conf/httpd.conf
sudo vi /usr/local/apache2/conf/extra/httpd-ssl.conf

sudo /usr/local/apache2/bin/apachectl configtest

yasu@hblamp:~$ sudo /usr/local/apache2/bin/apachectl start
Apache/2.4.54 mod_ssl (Pass Phrase Dialog)
Some of your private key files are encrypted for security reasons.
In order to read them you have to provide the pass phrases.

Private key www.example.com:443:0 (/usr/local/ssl/private/server.key)
Enter pass phrase:

OK: Pass Phrase Dialog successful.
yasu@hblamp:~$

yasu@hblamp:~$ sudo ps auxww | grep http
root        1262  0.0  0.2  12932  8724 ?        Ss   06:17   0:00 /usr/local/apache2/bin/httpd -k start
daemon      1263  0.0  0.1 758948  5992 ?        Sl   06:17   0:00 /usr/local/apache2/bin/httpd -k start
daemon      1264  0.0  0.1 758948  5992 ?        Sl   06:17   0:00 /usr/local/apache2/bin/httpd -k start
daemon      1265  0.0  0.1 758948  5992 ?        Sl   06:17   0:00 /usr/local/apache2/bin/httpd -k start
yasu        1348  0.0  0.0   6476  2256 pts/0    S+   06:18   0:00 grep --color=auto http
yasu@hblamp:~$

yasu@hblamp:~$ !518
sudo /usr/local/apache2/bin/apachectl -l
[sudo] password for yasu:
Compiled in modules:
  core.c
  mod_so.c
  http_core.c
  event.c
yasu@hblamp:~$ !520
sudo /usr/local/apache2/bin/apachectl -M | grep ssl
 ssl_module (shared)
yasu@hblamp:~$
```
![スクリーンショット 2022-10-21 15 19 13](https://user-images.githubusercontent.com/2076892/197126577-2fbc8a5d-0f4e-407d-a8b8-e4a3cbcd8564.png)



