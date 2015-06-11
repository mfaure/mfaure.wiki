Version 1 (pas certain de pouvoir créer un utilisateur)

```sql
CREATE USER 'myuser'@'localhost' IDENTIFIED BY '********';
GRANT ALL ON *.* TO 'jmyuser'@'localhost' IDENTIFIED BY '********';
GRANT GRANT OPTION ON *.* TO 'myuser'@'localhost' IDENTIFIED BY '********';
FLUSH PRIVILEGES;
```

Version 2

```sql
CREATE USER 'myuser'@'localhost' IDENTIFIED BY '********';
CREATE USER 'myuser'@'%' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'localhost' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON *.* TO 'myuser'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```