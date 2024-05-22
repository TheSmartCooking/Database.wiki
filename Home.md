# Welcome to the Database wiki!

# Initialization (*will be moved*)

## Step 1 - Installing MariaDB

Install the package:
```sh
sudo apt install mariadb-server
```

## Step 2 - Configuring MariaDB

Ensure that MariaDB is running with the `systemctl start` command.

```sh
sudo mysql_secure_installation
```
No need to set root password, then I recommend choosing `yes` to all the following options.

## Step 3 - Creating an Admin user

```sh
sudo mariadb
```
```sql
GRANT ALL ON *.* TO '<username>'@'localhost' IDENTIFIED BY '<password>' WITH GRANT OPTION;
```
```sql
FLUSH PRIVILEGES;
```
```sql
exit
```

# Useful MariaDB commands

## Login

Login with the following command:

```sh
mysql -u <username> -p
```

From a remote location:

```sh
mysql -u <username> -p -h <ip_adress>
```

## List the databases

All the databases:

```sh
SHOW DATABASES;
```

Only the created (unrequired) databases: 

```sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name NOT IN ('information_schema', 'mysql', 'performance_schema', 'sys');
```

## Create a new database

```sql
CREATE DATABASE <db_name>;
```

## Select a database

```sql
USE <database>;
```

## Show the tables

Tables list:

```sql
SHOW tables;
```

Table configuration:

```sql
DESCRIBE <table_name>
```

# Use code files

## Create the tables from an SQL file

```sh
mysql -u <username> -p < <filename.sql>
```