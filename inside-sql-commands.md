create table tweet(id int unsigned auto_increment, body varchar(140) not null, primary key (id)) engine=innodb;

alter table tweet add author varchar(100) not null;

alter table tweet add created_at timestamp NULL, add updated_at timestamp NULL;

insert into users(name, password, email) values ("Pip", "Hello", "plz@gmail.com");