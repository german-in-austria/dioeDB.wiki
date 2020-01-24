```
sudo docker exec $(sudo docker ps -q --filter name=r-dioe-db-dioe-db-postgres-1) pg_dump -U dioeuser dioedb > dioedb-2020-01-24.sql 2>dioedb-2020-01-24_sql.err
```