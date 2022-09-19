## DBを作成する際の手順
updated_atでは変更時に自動で日時が更新されるようになっている。

### 関数の作成
`create table files 
( id serial primary key,
  file_name varchar(64), 
  user_id int4 references users(id) ,
  user_name varchar(64), 
  share int4, 
    created_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL
  );`

### DBの作成
`create table files 
( id serial primary key,
  file_name varchar(64), 
  user_id int4 references users(id) , 
  share int4, 
    created_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at timestamp without time zone DEFAULT CURRENT_TIMESTAMP NOT NULL
  );`

### トリガーの作成
`CREATE TRIGGER trg_tests_updated_at BEFORE UPDATE ON files FOR EACH ROW EXECUTE PROCEDURE set_updated_at();`

![image](https://user-images.githubusercontent.com/74958006/190902687-7d390095-93b4-4ccb-907f-cead7f9c5729.png)
