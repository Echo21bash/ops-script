# Mysql知识库

## MySQL常见问题

### 通过系统线程查找占用CPU资源最高的SQL

1. 使用top查找CPU高的进程

   ```shell
   使用top -H命令打印出所有线程PID
   ```

2. 登陆数据库查询对应的id

   ```sql
   mysql >SELECT `name`,`type`,thread_os_id,processlist_id  FROM performance_schema.`threads` WHERE  thread_os_id=102626;
   ```

3. 查找对应processlist_id，可以确定出正在运行的SQL

   ```sql
   mysql > show processlist;
   ```

### 通过系统线程查找占用IO资源最高的SQL

1. 使用iotop命令打印出所有产生IO的线程

   ```shell
   iotop -u mysql
   ```

2. 通过performance_schema查找占用IO资源最高的线程

   ```sql
   mysql >SELECT `name`,`type`,thread_os_id,processlist_id  FROM performance_schema.`threads` WHERE  thread_os_id=210142;
   ```

3. 查找对应processlist_id，可以确定出正在运行的SQL 

   ```sql
   mysql > show processlist;

### MySQL 内存碎片排查

**异常表现**：`mysqld` 进程占用的物理内存（RSS / 匿名内存）持续攀升至约 **54GB（54,735.9 MB）**，远超 Buffer Pool 设定值，且在业务低峰期也不会自动回落。

```shell
awk '/Anonymous/ {sum+=$2} END {print sum/1024 " MB (Anonymous Memory)"}' /proc/$(pgrep -of mysqld)/smaps
```

```sql
SHOW GLOBAL STATUS LIKE 'Open_tables';
SHOW GLOBAL STATUS LIKE 'Opened_tables';
--- 初始 `table_open_cache` 过小（2048），导致大量表被频繁打开与关闭，`Opened_tables` 累计高达 **4.22 亿次**。
SET GLOBAL table_open_cache = 16384;
SET GLOBAL table_definition_cache = 8192;
```



## 安全相关

### 安全登录

* 通过mysql_config_editor命令

```shell
#通过mysql_config_editor配置登录方式
mysql_config_editor set -G itp -udba -h 172.16.2.204 -P 8066 -p
#查看配置内容，密码为隐藏增加安全性
[root ~]# mysql_config_editor print --all
[itp]
user = "dba"
password = *****
host = "172.16.2.204"
port = 8066
#通过--login-path参数快捷登录密码不会留痕
mysql --login-path=itp
```

### SSL加密登录

* 通过SSL加密

```sql
---查看SSL参数状态，查看have_ssl为YES，这表示MySQL已经支持SSL的安全连接
mysql> show variables like '%ssl%';

---创建强制使用ssl连接的账号
mysql> create user 'user'@'%' identified by 'Welcome_1';
mysql> grant all on *.* to 'user'@'%';
mysql> alter user 'user'@'%' require ssl;
---查看用户
mysql> use mysql;
mysql> select user,host,ssl_type from user ;
+------------------+--------------+----------+
| user             | host         | ssl_type | 
+------------------+--------------+----------+
| mycat            | %            |          | 
| root             | %            |          |
| user             | %            | ANY      |
| mysql.infoschema | localhost    |          | 
| mysql.session    | localhost    |          | 
| mysql.sys        | localhost    |          |
| root             | localhost    |          | 
+------------------+--------------+----------+

# 客户端使用“user”通过SSL安全连接方式连接MySQL。
mysql --ssl-ca=/usr/local/mysql/data/ca.pem \
--ssl-cert=/usr/local/mysql/data/client-cert.pem \
--ssl-key=/usr/local/mysql/data/client-key.pem \
-uuser -p

# 取消ssl验证:
mysql> alter user 'user'@'%' require none;
```

