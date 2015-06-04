```sql
CREATE USER 'myuser'@'localhost' IDENTIFIED BY '********';
GRANT ALL ON *.* TO 'jmyuser'@'localhost' IDENTIFIED BY '********';
GRANT GRANT OPTION ON *.* TO 'myuser'@'localhost' IDENTIFIED BY '********';
FLUSH PRIVILEGES;
```