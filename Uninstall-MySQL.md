

`[root@localhost mysql]# rpm -qa | grep -i '^mysql-'`

`MySQL-python-1.2.1-1`

`mysql-5.0.22-2.1.0.1`

`mysql-server-5.0.22-2.1.0.1`

`mysql-connector-odbc-3.51.12-2.2`

Un-installing older version of MySQL

`[root@localhost mysql]# rpm --nodeps -ev MySQL-python-1.2.1-1`

`[root@localhost mysql]# rpm --nodeps -ev mysql-5.0.22-2.1.0.1`

`[root@localhost mysql]# rpm --nodeps -ev mysql-server-5.0.22-2.1.0.1`

`warning: /var/log/mysqld.log saved as /var/log/mysqld.log.rpmsave`

`[root@localhost mysql]# rpm --nodeps -ev mysql-connector-odbc-3.51.12-2.2`

`[root@localhost mysql]#`