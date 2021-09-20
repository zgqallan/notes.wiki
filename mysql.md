Make mysql-server accessable from remote host：
1.install mysql on ubuntu 20.04
sudo apt-get update
sudo apt-get install mysql-server

2.connect to mysql using root locally
sudo mysql -uroot

3.create a database for your application
CREATE DATABASE IF NOT EXISTS mydb DEFAULT CHARSET utf8 COLLATE utf8_general_ci; 

4.create a user for the database and grant permission
CREATE USER 'username'@'%' IDENTIFIED BY 'password';
GRANT privileges ON mydb.* TO 'username'@'%'
flush privileges;

5.modify db configuration for remote connection
comment "bind-address = 127.0.0.1" in "/etc/mysql/mysql.conf.d/mysqld.cnf" 