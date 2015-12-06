# Oracle Database 12cを触ってみた

## はじめに

### データベースに接続

対話には、Oracle社の**SQLPlus***を使用する。

> SQL*Plus とは SQL を実行するためのインターフェイスユーティリティである。インスタンスの起動とマニュアル操作によるインタラクティブな SQL の実行が主であるが shell などのスクリプト言語と サイレントモード を併用することで簡単なバッチ処理にも使用できる。


#### sysdba 権限にて接続

From your host machine:

```
$ sqlplus / as sysdba

SQL*Plus: Release 12.1.0.2.0 Production on Sun Dec 6 06:21:10 2015

Copyright (c) 1982, 2014, Oracle.  All rights reserved.


Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options

SQL> _
```

#### インスタンスの起動

最初にOracleインスタンスを立ち上げる必要があるらしい

```
SQL> some_sql_commands_you_type;
*
ERROR at line 1:
ORA-01034: ORACLE not available
Process ID: 0
Session ID: 0 Serial number: 0
```

起動

```
SQL> startup
ORACLE instance started.

Total System Global Area 1577058304 bytes
Fixed Size		    2924832 bytes
Variable Size		 1023413984 bytes
Database Buffers	  536870912 bytes
Redo Buffers		   13848576 bytes
Database mounted.
Database opened.
```

#### DB一覧取得

ついついDBの一覧取得をしたくなってしまうところだが、Oracleにデータベースという概念は無い(一覧取得コマンドも存在せず)。

-> 代わりにスキーマという概念を用いる。


```
SQL> SHOW databases;			# MySQL風
SP2-0158: unknown SHOW option "databases"

SQL> SHOW dbs;					# mongoDB風
SP2-0158: unknown SHOW option "dbs"

SQL> .databases					# sqlite3風
SP2-0042: unknown command ".databases" - rest of line ignored.
```



### データベース環境情報の取得

まずは色々な情報を取得してみる。

#### バージョン確認 (v$version)

```
SQL> SELECT *
  2  FROM v$version;
BANNER
--------------------------------------------------------------------------------
    CON_ID
----------
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
	 0

PL/SQL Release 12.1.0.2.0 - Production
	 0

CORE	12.1.0.2.0	Production
	 0

BANNER
--------------------------------------------------------------------------------
    CON_ID
----------
TNS for Linux: Version 12.1.0.2.0 - Production
	 0

NLSRTL Version 12.1.0.2.0 - Production
	 0
```


#### インスタンス情報の取得 (v$instance)

現在接続しているインスタンス名、ホスト名、起動時刻など

```
SQL> SELECT INSTANCE_NAME, HOST_NAME, VERSION, STARTUP_TIME
  2  FROM V$INSTANCE;

INSTANCE_NAME
----------------
HOST_NAME
----------------------------------------------------------------
VERSION 	  STARTUP_T
----------------- ---------
orcl12c
ora12c66
12.1.0.2.0	  06-DEC-15
```

#### DBID情報の取得 (v$database)

現在接続しているインスタンスのDBID、チェックポイントなど

```
SQL> SQL> SELECT *
  2  FROM v$database;

     DBID NAME      CREATED   RESETLOGS_CHANGE# RESETLOGS
---------- --------- --------- ----------------- ---------
PRIOR_RESETLOGS_CHANGE# PRIOR_RES LOG_MODE     CHECKPOINT_CHANGE#
----------------------- --------- ------------ ------------------
ARCHIVE_CHANGE# CONTROL CONTROLFI CONTROLFILE_SEQUENCE# CONTROLFILE_CHANGE#
--------------- ------- --------- --------------------- -------------------
CONTROLFI OPEN_RESETL VERSION_T OPEN_MODE	     PROTECTION_MODE
--------- ----------- --------- -------------------- --------------------
PROTECTION_LEVEL     REMOTE_A ACTIVATION# SWITCHOVER# DATABASE_ROLE
-------------------- -------- ----------- ----------- ----------------
ARCHIVELOG_CHANGE# ARCHIVEL SWITCHOVER_STATUS	 DATAGUAR GUARD_S SUPPLEME SUP
------------------ -------- -------------------- -------- ------- -------- ---
SUP FORCE_LOGGING			    PLATFORM_ID
--- --------------------------------------- -----------
PLATFORM_NAME
--------------------------------------------------------------------------------
RECOVERY_TARGET_INCARNATION# LAST_OPEN_INCARNATION# CURRENT_SCN
---------------------------- ---------------------- -----------
FLASHBACK_ON	   SUP SUP DB_UNIQUE_NAME
------------------ --- --- ------------------------------
STANDBY_BECAME_PRIMARY_SCN FS_FAILOVER_STATUS	  FS_FAILOVER_CURRENT_TARGET
-------------------------- ---------------------- ------------------------------
FS_FAILOVER_THRESHOLD FS_FAIL
--------------------- -------
FS_FAILOVER_OBSERVER_HOST
--------------------------------------------------------------------------------
CON PRIMARY_DB_UNIQUE_NAME	   SUP MIN_REQUIRED_CAPTURE_CHANGE# CDB
--- ------------------------------ --- ---------------------------- ---
    CON_ID
----------
PENDING_ROLE_CHANGE_TASKS
--------------------------------------------------------------------------------
  CON_DBID FOR
---------- ---
 728162052 ORCL12C   05-DEC-15		 1594143 05-DEC-15

      DBID NAME      CREATED   RESETLOGS_CHANGE# RESETLOGS
---------- --------- --------- ----------------- ---------

(以後略)
```

#### DBAで接続可能なユーザ (v$pwfile_users)

パスワードファイル認証にエントリされている(= sysdba または sysoper システム権限がある)ユーザの一覧

```
SQL> SELECT *
  2  FROM v$pwfile_users;

USERNAME		       SYSDB SYSOP SYSAS SYSBA SYSDG SYSKM     CON_ID
------------------------------ ----- ----- ----- ----- ----- ----- ----------
SYS			       TRUE  TRUE  FALSE FALSE FALSE FALSE	    0
SYSDG			       FALSE FALSE FALSE FALSE TRUE  FALSE	    0
SYSBACKUP		       FALSE FALSE FALSE TRUE  FALSE FALSE	    0
SYSKM			       FALSE FALSE FALSE FALSE FALSE TRUE	    0
```

#### バージョン情報の取得 (product_component_version)

```
SQL> SELECT *
  2  FROM product_component_version;

PRODUCT
--------------------------------------------------------------------------------
VERSION
--------------------------------------------------------------------------------
STATUS
--------------------------------------------------------------------------------
NLSRTL
12.1.0.2.0
Production

Oracle Database 12c Enterprise Edition
12.1.0.2.0
64bit Production

PRODUCT
--------------------------------------------------------------------------------
VERSION
--------------------------------------------------------------------------------
STATUS
--------------------------------------------------------------------------------

PL/SQL
12.1.0.2.0
Production

TNS for Linux:
12.1.0.2.0

PRODUCT
--------------------------------------------------------------------------------
VERSION
--------------------------------------------------------------------------------
STATUS
--------------------------------------------------------------------------------
Production
```

#### オプション製品のインストール状況

trueはインストール済

```
SQL> SELECT *
  2  FROM v$option;

PARAMETER
----------------------------------------------------------------
VALUE								     CON_ID
---------------------------------------------------------------- ----------
Partitioning
TRUE									  0

Objects
TRUE									  0

Real Application Clusters
FALSE									  0


PARAMETER
----------------------------------------------------------------
VALUE								     CON_ID
---------------------------------------------------------------- ----------
Advanced replication
TRUE									  0

Bit-mapped indexes
TRUE									  0

Connection multiplexing
TRUE									  0

(中略)

86 rows selected.
```


## その他の情報取得コマンド




Oracle has no databases but schemas.

```
SQL> SELECT username
  2  FROM all_users
  3  ORDER BY username;
USERNAME
--------------------------------------------------------------------------------
ANONYMOUS
APEX_040200
APEX_PUBLIC_USER
APPQOSSYS
AUDSYS
CTXSYS
DBSNMP
DIP
DVF
DVSYS
FLOWS_FILES

USERNAME
--------------------------------------------------------------------------------
GSMADMIN_INTERNAL
GSMCATUSER
GSMUSER
LBACSYS
MDDATA
MDSYS
OJVMSYS
OLAPSYS
ORACLE_OCM
ORDDATA
ORDPLUGINS

(中略)

36 rows selected.
```

```
SQL> SELECT TABLESPACE_NAME FROM USER_TABLESPACES;

TABLESPACE_NAME
------------------------------
SYSTEM
SYSAUX
UNDOTBS1
TEMP
USERS
```

データベース一覧

```
該当するコマンド無し
```

テーブル一覧

```
SQL> SELECT * FROM TAB;
(略)

SQL> SELECT * FROM USER_TABLES;
(略)
```

テーブル定義

```
SQL> DESC <TABLE_NAME>
```

ユーザ一覧

```
SQL> SELECT USERNAME FROM DBA_USERS;
```


## SQLコマンド

### かの有名なDUAL表

内容は1行で、実データを伴わない関数の使用時に使うという

```
SQL> SELECT *
  2  FROM DUAL;

D
-
X
```

## 参考書の演習


