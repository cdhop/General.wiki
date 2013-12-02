### Create User

     mysql> CREATE USER 'username'@'%' IDENTIFIED BY 'password';

### Grant new user all access

    mysql> GRANT ALL ON *.* TO 'username'@'%';

### Verify the new account exists

    mysql> select host, user, password from user;
