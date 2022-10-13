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

>ディスクの空き容量<br>
>少なくとも 50 MB の一時的な空きディスクスペースがあることを確認してください。インストール後、サーバーは約10MBのディスクスペースを占有しています。<br>
>実際に必要なディスク容量は、選択した設定オプション、サードパーティモジュール、そしてもちろん、サーバー上にあるウェブサイトやサイトのサイズによって大きく異なります。<br>

>ANSI-Cコンパイラとビルドシステム<br>
>ANSI-Cコンパイラーがインストールされていることを確認してください。Free Software Foundation (FSF) の GNU C compiler (GCC) をお勧めします。<br>
>GCCがない場合は、少なくともベンダーのコンパイラがANSIに準拠していることを確認してください。また、PATHにはmakeのような基本的なビルドツールが含まれている必要があります。<br>

>正確な時間管理<br>
>HTTPプロトコルの要素は、一日の時間として表現されます。そこで、あなたのシステムに何らかの時刻同期機能を設定することを検討する必要があります。<br>
>通常、この目的のためには、ネットワークタイムプロトコル(NTP)をベースとしたntpdateやxntpdプログラムが使用されます。<br>
>NTPソフトウェアとパブリックタイムサーバーについての詳細は、NTPホームページをご覧ください。<br>

>Perl 5 [オプション] (英語)<br>
>apxs や dbmmanage などのサポートスクリプト（Perl で書かれています）には Perl 5 インタプリタが必要です（バージョン 5.003 以降で十分です）。<br>
>configure スクリプトで Perl 5 インタプリタが見つからない場合、該当するサポートスクリプトを使用することはできません。もちろん、Apache httpd のビルドと使用は可能です。