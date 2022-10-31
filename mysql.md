https://dev.mysql.com/doc/refman/8.0/ja/source-installation.html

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
```


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ pwd
/usr/local/mysql-8.0.31/bld
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cmake ..
-- Running cmake version 3.22.1
-- Found Git: /usr/bin/git (found version "2.34.1")
-- CMAKE_MODULE_PATH is /usr/local/mysql-8.0.31/cmake
-- MySQL 8.0.31
-- The C compiler identification is GNU 11.2.0
-- The CXX compiler identification is unknown
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
CMake Error at CMakeLists.txt:573 (PROJECT):
  No CMAKE_CXX_COMPILER could be found.

  Tell CMake where to find the compiler by setting either the environment
  variable "CXX" or the CMake cache entry CMAKE_CXX_COMPILER to the full path
  to the compiler, or to the compiler name if it is in the PATH.


-- Configuring incomplete, errors occurred!
See also "/usr/local/mysql-8.0.31/bld/CMakeFiles/CMakeOutput.log".
See also "/usr/local/mysql-8.0.31/bld/CMakeFiles/CMakeError.log".
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo apt-get update && sudo apt-get install build-essential


CMake Error at cmake/boost.cmake:108 (MESSAGE):
  You can download it with -DDOWNLOAD_BOOST=1 -DWITH_BOOST=<directory>

  This CMake script will look for boost in <directory>.  If it is not there,
  it will download and unpack it (in that directory) for you.

  You can also download boost manually, from
  https://boostorg.jfrog.io/artifactory/main/release/1.77.0/source/boost_1_77_0.tar.bz2


  If you are inside a firewall, you may need to use an https proxy:

  export https_proxy=http://example.com:80

Call Stack (most recent call first):
  cmake/boost.cmake:277 (COULD_NOT_FIND_BOOST)
  CMakeLists.txt:1540 (INCLUDE)



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/
CMake Warning:
  No source or binary directory provided.  Both will be assumed to be the
  same as the current working directory, but note that this warning will
  become a fatal error in future CMake releases.


CMake Error: The source directory "/usr/local/mysql-8.0.31/bld" does not appear to contain CMakeLists.txt.
Specify --help for usage, or press the help button on the CMake GUI.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/　-DBUILD_CONFIG=mysql_release -D CMAKE_INSTALL_PREFIX=/usr/local -S /usr/local/mysql-8.0.31 -B /usr/local/mysql-8.0.31/bld

CMake Error at cmake/readline.cmake:92 (MESSAGE):
  Curses library not found.  Please install appropriate package,

      remove CMakeCache.txt and rerun cmake.On Debian/Ubuntu, package name is libncurses5-dev, on Redhat and derivates it is ncurses-devel.
Call Stack (most recent call first):
  cmake/readline.cmake:126 (FIND_CURSES)
  cmake/readline.cmake:220 (MYSQL_USE_BUNDLED_EDITLINE)
  CMakeLists.txt:1869 (MYSQL_CHECK_EDITLINE)


-- Configuring incomplete, errors occurred!
See also "/usr/local/mysql-8.0.31/bld/CMakeFiles/CMakeOutput.log".
See also "/usr/local/mysql-8.0.31/bld/CMakeFiles/CMakeError.log".
yasu@hblamp:/usr/local/mysql-8.0.31/bld$



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo apt -y install libncurses5-dev

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo rm CMakeCache.txt
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/　-DBUILD_CONFIG=mysql_release -D CMAKE_INSTALL_PREFIX=/usr/local -S /usr/local/mysql-8.0.31 -B /usr/local/mysql-8.0.31/bld


CMake Error at /usr/share/cmake-3.22/Modules/FindPackageHandleStandardArgs.cmake:230 (message):
  Could NOT find PkgConfig (missing: PKG_CONFIG_EXECUTABLE)
Call Stack (most recent call first):
  /usr/share/cmake-3.22/Modules/FindPackageHandleStandardArgs.cmake:594 (_FPHSA_FAILURE_MESSAGE)
  /usr/share/cmake-3.22/Modules/FindPkgConfig.cmake:99 (find_package_handle_standard_args)
  cmake/pkg-config.cmake:36 (FIND_PACKAGE)
  cmake/rpc.cmake:51 (MYSQL_CHECK_PKGCONFIG)
  plugin/group_replication/libmysqlgcs/cmake/configure.cmake:34 (MYSQL_CHECK_RPC)
  plugin/group_replication/libmysqlgcs/CMakeLists.txt:34 (INCLUDE)


-- Configuring incomplete, errors occurred!
See also "/usr/local/mysql-8.0.31/bld/CMakeFiles/CMakeOutput.log".
See also "/usr/local/mysql-8.0.31/bld/CMakeFiles/CMakeError.log".
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo apt -y install pkg-config

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/　-DBUILD_CONFIG=mysql_release -D CMAKE_INSTALL_PREFIX=/usr/local -S /usr/local/mysql-8.0.31 -B /usr/local/mysql-8.0.31/bld

-- CMAKE_CXX_FLAGS_DEBUG: -DSAFE_MUTEX -DENABLED_DEBUG_SYNC -g
-- CMAKE_CXX_FLAGS_RELWITHDEBINFO: -ffunction-sections -fdata-sections -O2 -g -DNDEBUG -g1
-- CMAKE_CXX_FLAGS_RELEASE: -ffunction-sections -fdata-sections -O3 -DNDEBUG
-- CMAKE_CXX_FLAGS_MINSIZEREL: -ffunction-sections -fdata-sections -Os -DNDEBUG
-- CMAKE_C_LINK_FLAGS:
-- CMAKE_CXX_LINK_FLAGS:
-- CMAKE_EXE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_MODULE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_SHARED_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- Configuring done
-- Generating done
-- Build files have been written to: /usr/local/mysql-8.0.31/bld
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo make install


yasu@hblamp:/usr/local/mysql-8.0.31$ pwd
/usr/local/mysql-8.0.31
yasu@hblamp:/usr/local/mysql-8.0.31$


yasu@hblamp:/usr/local/mysql-8.0.31$ sudo groupadd mysql
yasu@hblamp:/usr/local/mysql-8.0.31$ sudo useradd -r -g mysql mysql

yasu@hblamp:/usr/local/mysql-8.0.31$ sudo chown -R mysql:mysql /usr/local/mysql-8.0.31
yasu@hblamp:/usr/local/mysql-8.0.31$




yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo mkdir mysql-files
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo chown mysql:mysql mysql-files
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo chmod 750 mysql-files
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


2022-10-24T02:13:52.407052Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 1371
2022-10-24T02:13:52.453183Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-24T02:13:53.119858Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-24T02:13:56.721144Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: D.<8IfrEF<ko
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --initialize --user=mysql
2022-10-24T02:13:52.407052Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 1371
2022-10-24T02:13:52.453183Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-24T02:13:53.119858Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-24T02:13:56.721144Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: D.<8IfrEF<ko
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --initialize --user=mysql
2022-10-24T02:16:22.667355Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 1420
2022-10-24T02:16:22.668719Z 0 [ERROR] [MY-010457] [Server] --initialize specified but the data directory has files in it. Aborting.
2022-10-24T02:16:22.668728Z 0 [ERROR] [MY-013236] [Server] The designated data directory /usr/local/mysql-8.0.31/bld/data/ is unusable. You can remove all files that the server added to it.
2022-10-24T02:16:22.670831Z 0 [ERROR] [MY-010119] [Server] Aborting
2022-10-24T02:16:22.671047Z 0 [System] [MY-010910] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld: Shutdown complete (mysqld 8.0.31)  Source distribution.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysqld
yasu        1422  0.0  0.0   6476  2324 pts/0    S+   02:16   0:00 grep --color=auto mysqld
yasu@hblamp:/usr/local/mysql-8.0.31/bld

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo chmod 777 /tmp/mysql.sock
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cp ./support-files/mysql.server /etc/init.d/mysqld
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ls /etc/init.d/
apparmor	  cryptdisks	    hwclock.sh	       kmod		mysqld	       plymouth-log    ssh		    uuidd
apport		  cryptdisks-early  irqbalance	       lvm2		open-iscsi     procps	       udev
console-setup.sh  dbus		    iscsid	       lvm2-lvmpolld	open-vm-tools  rsync	       ufw
cron		  grub-common	    keyboard-setup.sh  multipath-tools	plymouth       screen-cleanup  unattended-upgrades
yasu@hblamp:/usr/local/mysql-8.0.31/bld$



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo /etc/init.d/mysqld start
Starting mysqld (via systemctl): mysqld.serviceJob for mysqld.service failed because the control process exited with error code.
See "systemctl status mysqld.service" and "journalctl -xeu mysqld.service" for details.
 failed!
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo journalctl -xeu mysqld.service
~
~
~
~
Oct 24 02:32:24 hblamp systemd[1]: Starting LSB: start and stop MySQL...
░░ Subject: A start job for unit mysqld.service has begun execution
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ A start job for unit mysqld.service has begun execution.
░░
░░ The job identifier is 802.
Oct 24 02:32:24 hblamp mysqld[1576]: Starting MySQL
Oct 24 02:32:24 hblamp mysqld[1576]: .
Oct 24 02:32:24 hblamp mysqld[1584]: Logging to '/usr/local/data/hblamp.err'.
Oct 24 02:32:27 hblamp mysqld[1576]: .. * The server quit without updating PID file (/usr/local/data/hblamp.pid).
Oct 24 02:32:27 hblamp systemd[1]: mysqld.service: Control process exited, code=exited, status=1/FAILURE
░░ Subject: Unit process exited
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ An ExecStart= process belonging to unit mysqld.service has exited.
░░
░░ The process' exit code is 'exited' and its exit status is 1.
Oct 24 02:32:27 hblamp systemd[1]: mysqld.service: Failed with result 'exit-code'.
░░ Subject: Unit failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ The unit mysqld.service has entered the 'failed' state with result 'exit-code'.
Oct 24 02:32:27 hblamp systemd[1]: Failed to start LSB: start and stop MySQL.
░░ Subject: A start job for unit mysqld.service has failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ A start job for unit mysqld.service has finished with a failure.
░░
░░ The job identifier is 802 and the job result is failed.
Oct 24 02:32:27 hblamp systemd[1]: mysqld.service: Consumed 1.922s CPU time.
░░ Subject: Resources consumed by unit runtime
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ The unit mysqld.service completed and consumed the indicated resources.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


░░ Subject: A start job for unit mysqld.service has begun execution
2022-10-24T02:41:12.057455Z 0 [System] [MY-010116] [Server] /usr/local/bin/mysqld (mysqld 8.0.31) starting as process 1844
2022-10-24T02:41:12.150759Z 0 [Warning] [MY-010075] [Server] No existing UUID has been found, so we assume that this is the first time that this server has been started. Generating a new UUID: 5290df0e-5345-11ed-b6dc-000c29a5a8ad.
2022-10-24T02:41:12.186747Z 1 [ERROR] [MY-011011] [Server] Failed to find valid data directory.
2022-10-24T02:41:12.189290Z 0 [ERROR] [MY-010020] [Server] Data Dictionary initialization failed.
2022-10-24T02:41:12.189315Z 0 [ERROR] [MY-010119] [Server] Aborting
2022-10-24T02:41:12.195758Z 0 [System] [MY-010910] [Server] /usr/local/bin/mysqld: Shutdown complete (mysqld 8.0.31)  Source distribution.
2022-10-24T02:45:14.744333Z 0 [System] [MY-010116] [Server] /usr/local/bin/mysqld (mysqld 8.0.31) starting as process 2030
2022-10-24T02:45:14.756811Z 1 [ERROR] [MY-011011] [Server] Failed to find valid data directory.
2022-10-24T02:45:14.757311Z 0 [ERROR] [MY-010020] [Server] Data Dictionary initialization failed.
2022-10-24T02:45:14.757337Z 0 [ERROR] [MY-010119] [Server] Aborting
2022-10-24T02:45:14.757890Z 0 [System] [MY-010910] [Server] /usr/local/bin/mysqld: Shutdown complete (mysqld 8.0.31)  Source distribution.
2022-10-24T02:49:26.733450Z 0 [System] [MY-010116] [Server] /usr/local/bin/mysqld (mysqld 8.0.31) starting as process 1291
2022-10-24T02:49:26.796259Z 1 [ERROR] [MY-011011] [Server] Failed to find valid data directory.
2022-10-24T02:49:26.797682Z 0 [ERROR] [MY-010020] [Server] Data Dictionary initialization failed.
2022-10-24T02:49:26.797714Z 0 [ERROR] [MY-010119] [Server] Aborting
2022-10-24T02:49:26.810649Z 0 [System] [MY-010910] [Server] /usr/local/bin/mysqld: Shutdown complete (mysqld 8.0.31)  Source distribution.
/usr/local/data/hblamp.err (END)

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --initialize --user=mysql
2022-10-24T03:02:07.827882Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 1394
2022-10-24T03:02:07.838477Z 0 [ERROR] [MY-010457] [Server] --initialize specified but the data directory has files in it. Aborting.
2022-10-24T03:02:07.838492Z 0 [ERROR] [MY-013236] [Server] The designated data directory /usr/local/mysql-8.0.31/bld/data/ is unusable. You can remove all files that the server added to it.
2022-10-24T03:02:07.840268Z 0 [ERROR] [MY-010119] [Server] Aborting
2022-10-24T03:02:07.850398Z 0 [System] [MY-010910] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld: Shutdown complete (mysqld 8.0.31)  Source distribution.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$



/usr/local/mysql-8.0.31/bld/opt/mysql/data

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cat /usr/local/mysql-8.0.31/bld/opt/my.cnf
[mysqld]
basedir=/usr/local/mysql-8.0.31/bld/opt/mysql
datadir=/usr/local/mysql-8.0.31/bld/opt/mysql/data
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/opt/my.cnf --initialize --user=mysql


░░ The job identifier is 800.
Oct 24 03:15:25 hblamp mysqld[1588]: Starting MySQL
Oct 24 03:15:26 hblamp mysqld[1588]: . * The server quit without updating PID file (/usr/local/data/hblamp.pid).
Oct 24 03:15:26 hblamp systemd[1]: mysqld.service: Control process exited, code=exited, status=1/FAILURE
░░ Subject: Unit process exited
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ An ExecStart= process belonging to unit mysqld.service has exited.
░░
░░ The process' exit code is 'exited' and its exit status is 1.
Oct 24 03:15:26 hblamp systemd[1]: mysqld.service: Failed with result 'exit-code'.
░░ Subject: Unit failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ The unit mysqld.service has entered the 'failed' state with result 'exit-code'.
Oct 24 03:15:26 hblamp systemd[1]: Failed to start LSB: start and stop MySQL.
░░ Subject: A start job for unit mysqld.service has failed
░░ Defined-By: systemd
░░ Support: http://www.ubuntu.com/support
░░
░░ A start job for unit mysqld.service has finished with a failure.
░░
░░ The job identifier is 800 and the job result is failed.


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/opt/my.cnf --initialize --user=mysql
2022-10-24T03:21:44.358527Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 1897
2022-10-24T03:21:44.368180Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-24T03:21:44.889787Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-24T03:21:46.989632Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: WywZ,lGke6rE
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ls /usr/local/mysql-8.0.31/bld/opt/mysql/data
 auto.cnf     client-cert.pem	  '#ib_16384_1.dblwr'  '#innodb_redo'   mysql.ibd	     public_key.pem    sys
 ca-key.pem   client-key.pem	   ib_buffer_pool      '#innodb_temp'   performance_schema   server-cert.pem   undo_001
 ca.pem      '#ib_16384_0.dblwr'   ibdata1	        mysql	        private_key.pem      server-key.pem    undo_002
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


pid-file=/usr/local/datad/hblamp.pi



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/opt/my.cnf --initialize --user=mysql
2022-10-24T05:47:12.752694Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 2640
2022-10-24T05:47:12.762178Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-24T05:47:13.311280Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-24T05:47:15.718490Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: pZZq9UFi0Y._
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/opt/my.cnf --initialize --user=mysql --console
2022-10-24T05:53:36.146708Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 2831
2022-10-24T05:53:36.155877Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-24T05:53:36.723505Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-24T05:53:38.863708Z 6 [Note] [MY-010454] [Server] A temporary password is generated for root@localhost: mBK,u51O7soo
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


bin/mysqld --initialize --user=mysql



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo cat opt/my.cnf
[mysqld]
basedir=/usr/local/mysql-8.0.31/bld/
datadir=/usr/local/mysql-8.0.31/bld/opt/mysql/data

pid-file=/usr/local/mysql-8.0.31/bld/datad/hblamp.pi

### Log
log_timestamps=SYSTEM
explicit_defaults_for_timestamp=TRUE
# error log
log_error=/usr/local/mysql-8.0.31/bld/mysql-error.log
# query log
general_log=ON
general_log_file=/usr/local/mysql-8.0.31/bld/mysql-query.log
# slow query log
slow_query_log=ON
long_query_time=3
slow_query_log_file=/usr/local/mysql-8.0.31/bld/mysql-slow.log
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo /etc/init.d/mysqld start
Starting mysqld (via systemctl): mysqld.serviceWarning: The unit file, source configuration file or drop-ins of mysqld.service changed on disk. Run 'systemctl daemon-reload' to reload units.
.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql
yasu        3667  0.0  0.0   6476  2228 pts/0    S+   06:34   0:00 grep --color=auto mysql
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo systemctl daemon-reload
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo systemctl daemon-reload
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo /etc/init.d/mysqld start
Starting mysqld (via systemctl): mysqld.service.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql
yasu        3796  0.0  0.0   6476  2280 pts/0    S+   06:35   0:00 grep --color=auto mysql
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo systemctl status mysqld
● mysqld.service - LSB: start and stop MySQL
     Loaded: loaded (/etc/init.d/mysqld; generated)
     Active: active (exited) since Mon 2022-10-24 06:33:39 UTC; 2min 35s ago
       Docs: man:systemd-sysv-generator(8)
        CPU: 22ms

Oct 24 06:33:38 hblamp systemd[1]: Starting LSB: start and stop MySQL...
Oct 24 06:33:39 hblamp mysqld[3653]: Starting MySQL
Oct 24 06:33:39 hblamp mysqld[3653]:  * Couldn't find MySQL server (/usr/local/mysql-8.0.31/bld//bin/mysqld_safe)
Oct 24 06:33:39 hblamp systemd[1]: Started LSB: start and stop MySQL.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo vi /etc/init.d/mysqld

basedir=/usr/local/mysql-8.0.31/bld/
datadir=/usr/local/mysql-8.0.31/bld/opt/mysql/data



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld_safe --user=mysql &
[1] 1227
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql
[sudo] password for yasu:
root        1227  0.1  0.1  10840  5380 pts/0    T    02:49   0:00 sudo bin/mysqld_safe --user=mysql
yasu        1229  0.0  0.0   6476  2244 pts/0    S+   02:49   0:00 grep --color=auto mysql

[1]+  Stopped                 sudo bin/mysqld_safe --user=mysql
yasu@hblamp:/usr/local/mysql-8.0.31/bld$





yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo mysql -u root -p
Enter password:
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo touch /tmp/mysql.sock

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo chown mysql:mysql /tmp/mysql.sock
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ls -la /tmp | grep mysql
-rw-r--r--  1 mysql mysql      0 Oct 25 02:54 mysql.sock
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps ax | grep mysqld
   1227 pts/0    T      0:00 sudo bin/mysqld_safe --user=mysql
   1374 pts/0    S+     0:00 grep --color=auto mysqld
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


socket=/tmp/mysql.sock




mBK,u51O7soo



yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/opt/my.cnf --initialize-insecure --user=mysql
2022-10-25T05:16:07.993562Z 0 [System] [MY-013169] [Server] /usr/local/mysql-8.0.31/bld/runtime_output_directory/mysqld (mysqld 8.0.31) initializing of server in progress as process 1384
2022-10-25T05:16:08.026817Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2022-10-25T05:16:08.676698Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2022-10-25T05:16:11.616567Z 6 [Warning] [MY-010453] [Server] root@localhost is created with an empty password ! Please consider switching off the --initialize-insecure option.
yasu@hblamp:/usr/local/mysql-8.0.31/bld$



yasu@hblamp:/usr/local$ sudo tar xvf mysql-8.0.31.tar.gz

ln -s /usr/local/mysql-8.0.31 mysql

yasu@hblamp:~$ export PATH=$PATH:/usr/local/mysql/bin


yasu@hblamp:/usr/local/mysql-8.0.31/mysql-src$ sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/ ..

ride -Wmissing-include-dirs -Wextra-semi -Wlogical-op
-- CMAKE_CXX_FLAGS_DEBUG: -DSAFE_MUTEX -DENABLED_DEBUG_SYNC -g
-- CMAKE_CXX_FLAGS_RELWITHDEBINFO: -ffunction-sections -fdata-sections -O2 -g -DNDEBUG -g1
-- CMAKE_CXX_FLAGS_RELEASE: -ffunction-sections -fdata-sections -O3 -DNDEBUG
-- CMAKE_CXX_FLAGS_MINSIZEREL: -ffunction-sections -fdata-sections -Os -DNDEBUG
-- CMAKE_C_LINK_FLAGS:
-- CMAKE_CXX_LINK_FLAGS:
-- CMAKE_EXE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_MODULE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_SHARED_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- Configuring done
-- Generating done
-- Build files have been written to: /usr/local/mysql-8.0.31/mysql-src
yasu@hblamp:/usr/local/mysql-8.0.31/mysql-src$



sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/　-DBUILD_CONFIG=mysql_release -D CMAKE_INSTALL_PREFIX=/usr/local -S /usr/local/mysql-8.0.31 -B /usr/local/mysql-8.0.31/bld

-- CMAKE_CXX_FLAGS_DEBUG: -DSAFE_MUTEX -DENABLED_DEBUG_SYNC -g
-- CMAKE_CXX_FLAGS_RELWITHDEBINFO: -ffunction-sections -fdata-sections -O2 -g -DNDEBUG -g1
-- CMAKE_CXX_FLAGS_RELEASE: -ffunction-sections -fdata-sections -O3 -DNDEBUG
-- CMAKE_CXX_FLAGS_MINSIZEREL: -ffunction-sections -fdata-sections -Os -DNDEBUG
-- CMAKE_C_LINK_FLAGS:
-- CMAKE_CXX_LINK_FLAGS:
-- CMAKE_EXE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_MODULE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_SHARED_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- Configuring done
-- Generating done
-- Build files have been written to: /usr/local/mysql-8.0.31/bld
yasu@hblamp:/usr/local/mysql-8.0.31/mysql-src$



yasu@hblamp:/usr/local/mysql-8.0.31/mysql-src$ sudo cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=/usr/local/src/ ..

-- CMAKE_CXX_FLAGS_DEBUG: -DSAFE_MUTEX -DENABLED_DEBUG_SYNC -g
-- CMAKE_CXX_FLAGS_RELWITHDEBINFO: -ffunction-sections -fdata-sections -O2 -g -DNDEBUG -g1
-- CMAKE_CXX_FLAGS_RELEASE: -ffunction-sections -fdata-sections -O3 -DNDEBUG
-- CMAKE_CXX_FLAGS_MINSIZEREL: -ffunction-sections -fdata-sections -Os -DNDEBUG
-- CMAKE_C_LINK_FLAGS:
-- CMAKE_CXX_LINK_FLAGS:
-- CMAKE_EXE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_MODULE_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- CMAKE_SHARED_LINKER_FLAGS -Wl,-Bsymbolic-functions -flto=auto -ffat-lto-objects -flto=auto -Wl,-z,relro
-- Configuring done
-- Generating done
-- Build files have been written to: /usr/local/mysql-8.0.31/mysql-src
yasu@hblamp:/usr/local/mysql-8.0.31/mysql-src$



-- Up-to-date: /usr/local/man/man1/mysqlrouter.1
-- Up-to-date: /usr/local/man/man1/mysqlrouter_passwd.1
-- Up-to-date: /usr/local/man/man1/mysqlrouter_plugin_info.1
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


sudo bin/mysqld --defaults-file=/usr/local/mysql-8.0.31/bld/my.cnf --initialize-insecure --user=mysql



/usr/local/mysql-8.0.31/bld/mysql/data


2022-10-30T02:26:10.114742Z 0 [System] [MY-010116] [Server] /usr/local/bin/mysqld (mysqld 8.0.31) starting as process 1714
2022-10-30T02:26:10.175992Z 1 [ERROR] [MY-011011] [Server] √
2022-10-30T02:26:10.176309Z 0 [ERROR] [MY-010020] [Server] Data Dictionary initialization failed.
2022-10-30T02:26:10.176328Z 0 [ERROR] [MY-010119] [Server] Aborting
2022-10-30T02:26:10.176768Z 0 [System] [MY-010910] [Server] /usr/local/bin/mysqld: Shutdown complete (mysqld 8.0.31)  Source distribution.


 1627  sudo vi /usr/local/mysql-8.0.31/bld/my.cnf
 
 
 [mysqld]
basedir=/usr/local/mysql-8.0.31/bld/mysql
datadir=/usr/local/mysql-8.0.31/bld/mysql/data

bin/mysqld --initialize --user=mysql

/usr/local/mysql-8.0.31/bld/mysql/share/errmsg.sys

/usr/local/data/hblamp.err


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo service mysql start
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql
root        1710  0.0  0.0   2888  1856 ?        S    03:20   0:00 /bin/sh /usr/local/bin/mysqld_safe --datadir=/usr/local/data --pid-file=/usr/local/data/hblamp.pid
mysql       1794 26.3  9.9 1294004 395800 ?      Sl   03:20   0:03 /usr/local/bin/mysqld --basedir=/usr/local --datadir=/usr/local/data --plugin-dir=/usr/local/lib/plugin --user=mysql --log-error=hblamp.err --pid-file=/usr/local/data/hblamp.pid
yasu        1846  0.0  0.0   6476  2432 pts/0    S+   03:20   0:00 grep --color=auto mysql
yasu@hblamp:/usr/local/mysql-8.0.31/bld$

yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo service mysql start
yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql
root        1710  0.0  0.0   2888  1856 ?        S    03:20   0:00 /bin/sh /usr/local/bin/mysqld_safe --datadir=/usr/local/data --pid-file=/usr/local/data/hblamp.pid
mysql       1794 26.3  9.9 1294004 395800 ?      Sl   03:20   0:03 /usr/local/bin/mysqld --basedir=/usr/local --datadir=/usr/local/data --plugin-dir=/usr/local/lib/plugin --user=mysql --log-error=hblamp.err --pid-file=/usr/local/data/hblamp.pid
yasu        1846  0.0  0.0   6476  2432 pts/0    S+   03:20   0:00 grep --color=auto mysql
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo ps auxww | grep mysql
root        1377  0.0  0.0   2888  1860 ?        S    03:45   0:00 /bin/sh /usr/local/bin/mysqld_safe --datadir=/usr/local/data --pid-file=/usr/local/data/hblamp.pid
mysql       1463  1.9  9.9 1295176 395076 ?      Sl   03:45   0:05 /usr/local/bin/mysqld --basedir=/usr/local --datadir=/usr/local/data --plugin-dir=/usr/local/lib/plugin --user=mysql --log-error=hblamp.err --pid-file=/usr/local/data/hblamp.pid
yasu        1544  0.0  0.0   6476  2280 pts/0    S+   03:50   0:00 grep --color=auto mysql
yasu@hblamp:/usr/local/mysql-8.0.31/bld$


yasu@hblamp:/usr/local/mysql-8.0.31/bld$ sudo bin/mysqladmin version
bin/mysqladmin  Ver 8.0.31 for Linux on x86_64 (Source distribution)
Copyright (c) 2000, 2022, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Server version		8.0.31
Protocol version	10
Connection		Localhost via UNIX socket
UNIX socket		/tmp/mysql.sock
Uptime:			56 sec

Threads: 2  Questions: 6  Slow queries: 0  Opens: 136  Flush tables: 3  Open tables: 55  Queries per second avg: 0.107
yasu@hblamp:/usr/local/mysql-8.0.31/bld$



mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.03 sec)

mysql>
```