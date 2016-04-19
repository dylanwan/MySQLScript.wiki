By default remote access to the MySQL database server is disabled for security reasons. However, some time you need to provide remote access to database server.  Here are the steps of how to setup a user account and access a mysql server remotely.


## Edit the my.cnf file

Here is the entries in /etc/my.cnf
```
[mysqld]
bind-address=<ip address>
```

## Restart MySQL

```
sudo /etc/init.d/mysql restart
```


## Grant the access to the remote machines

