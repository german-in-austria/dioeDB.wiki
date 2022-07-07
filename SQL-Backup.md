```
sudo docker exec $(sudo docker ps -q --filter name=r-Dioe-DN-dioe-db-postgres-1) pg_dump -U dioeuser dioedb > dioedb-2022-07-07.sql 2>dioedb-2020-07-07_sql.err
```
```
su - postgres
cd data
psql -U dioeuser dioedb

DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;

Strg + d

psql -U dioeuser dioedb -f backupfile.sql
```