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