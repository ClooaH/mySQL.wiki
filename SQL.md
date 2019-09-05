# Commando

## Skapa en ny user

grant all privileges  on *.* to 'username'@'localhost' indentified by 'password';

sudo service mysql restart

mysql -u 'username' -p

id() -> int unsigned auto increment primary key (id)

show, alter, describe, select, etc.

show table test; show database sqlintro; select * from test; describe test;

insert into table(name) values ();

select * from tablename1 join tablename2 on tablename1.user.id = users.id;

select tablename1.*, tablename2.name from tweet, users where user_id = users.id;