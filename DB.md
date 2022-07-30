```
ssh-keygen -f alice (no passphrase)
ssh-keygen -f bob (no passphrase)
```

```
sqlite3 users.db

create table users(username varchar(255) primary key, pubkey text);
insert into users (username, pubkey) VALUES ('alice', readfile('alice.pub'));
insert into users (username, pubkey) VALUES ('bob', readfile('bob.pub'));

```