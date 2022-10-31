# 課題としていただきました<br>ソースインストールによるLAMP環境の構築やってみます。
> * ホストOS(macOS HighSirtts 10.13.6)<br>
> * VMware Fusion 8.5.10  
> * 仮想マシン(Ubuntu 22.04.1 LTS)  
> * Apache httpd-2.4.54
> * MySQL 8.0.22  
> * PHP 7.4.13  
> * WordPress 5.5.3

```
2022/10/14  
12,14,14 ３日間で合計約5-６時間程度の作業apacheのコンパイル手前あたりまで進捗`
色々久しぶりで、何が何だったか記憶を探りつつ、新たに調べつつ
共有ライブラリあたりの知識が随分怪しい。。のを体感したのと、実は現時点での一番苦労したのは、VMwareかVirtualHostか、他でもの環境の構築だったりもしました。`
VPSのアカウントも返却して、環境がなかったので、、久しぶりにVMwareとか、VirtualHost起動しましたが、、何がなんだかさっぱりからの開始でした。`
サクッと使えるなんらかの試験環境に慣れておく必要はあるなと。
```

```
2022/10/17(（月）  
本日の２時間程度の作業でapache起動
expatのインストールあたりで少しもたついた。やっぱりライブラリとかmakeとかあたりの知識がすっかり無くなってる。。
研修生方のブログを見るとopensslくらいはインストールされているようなので、とりあえず、それくらいは入れてひとまずapache完了として
次へ進もうと思います。
```

```
2022/10/21（金）  
3日間合計６時間程度mod_sslが組み込まれないと勘違いした状態ではまり込んでました。。
ちゃんと設定ファイル書いて起動すればモジュールの一覧に出てきました。
インストールの段階で組み込まれて一覧に表示されるのではなく、設定して再起動した段階で組み込まれるのかな？
その辺りをきちんと理解して入ればすんなり進めたのに、それを知らずに試行錯誤して時間を費やしてしまいましたが
httpsで通信できるのを確認できたので、とりあえず、apache完了にして次MariaDBに進みます。
ドキュメントは一旦全作業完了後、清書する必要はある。
```

```
2022/10/28（金）  
１週間約10時間強費やしてようやく一旦完了（コンパイルのための時間は除く）
mysqlのコンパイルに時間がかかったり、途中で止まることを何度か繰り返し(-j2)オプションのせい？
dataディレクトリの指定を間違っていたためインストール後にmysqlが起動しないことにずいぶん悩まされました。。
作業ログから清書して提出しようと思います。
```

## vmware fusion
https://jp.ubuntu.com/download<br>
からisoイメージをダウンロードして<br>
追加　　新規作成　　ディスクまたはイメージからを選択してダウンロードしてきたisoイメージをドラッグアンドドロップ<br>
起動するとインストールが始まる<br>
キーボード選択とopensshのインストールにチェックを入れた以外はそのまま続けるを選択してひとまず完了<br>
メモリは4096 ディスク容量は50G

```
yasu@hblamp:~$ cat /proc/meminfo | egrep -i total
MemTotal:        3983140 kB
SwapTotal:       3984380 kB
VmallocTotal:   34359738367 kB
HugePages_Total:       0
yasu@hblamp:~$

yasu@hblamp:~$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              389M  1.6M  388M   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   24G  6.5G   16G  29% /
tmpfs                              1.9G     0  1.9G   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
/dev/sda2                          2.0G  127M  1.7G   7% /boot
tmpfs                              389M  4.0K  389M   1% /run/user/1000
yasu@hblamp:~$

yasu@hblamp:~$ cat /etc/os-release | egrep -i NAME
PRETTY_NAME="Ubuntu 22.04.1 LTS"
NAME="Ubuntu"
VERSION_CODENAME=jammy
UBUNTU_CODENAME=jammy
yasu@hblamp:~$
```


