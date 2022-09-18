## shareテーブルを作成した

### 必要となるコマンド

`create table share ( id serial primary key, file_name varchar(64), user_id int4 references users(id) , share int4);`

![image](https://user-images.githubusercontent.com/74958006/190892787-3854b711-287b-4e63-8ec2-9d8add855bd6.png)

