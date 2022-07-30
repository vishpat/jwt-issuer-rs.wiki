```
ssh-keygen -f alice (no passphrase)
ssh-keygen -f alice -e -m pem > alice.pub.pem

ssh-keygen -f bob (no passphrase)
ssh-keygen -f bob -e -m pem > bob.pub.pem
```

```
sqlite3 users.db

create table users(username varchar(255) primary key, pubkey text);
insert into users (username, pubkey) VALUES ('alice', readfile('alice.pub.pem'));
insert into users (username, pubkey) VALUES ('bob', readfile('bob.pub.pem'));

```