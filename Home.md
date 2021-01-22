Welcome to the MyDB wiki!

My DB Chuletas ;)

### Truncar todas las tablas (borra datos, no estructura)

```
mysql -u user -h 127.0.0.1 -ppass -Nse 'show tables' db-name | while read table; do mysql  -u user -h 127.0.0.1 -ppass -e "truncate table $table" db-name; done
```

### Backups

[Estrategias de backup en mysql](
https://www.linode.com/docs/databases/mysql/back-up-your-mysql-databases)

En caso de Drupal puedes usar drush
```
drush sql-dump > /path/to/backup_dir/database-backup.sql
```
