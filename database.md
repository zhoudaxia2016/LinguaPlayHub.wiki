# 数据库

数据库使用mysql

## 数据库备份
- 命令导出数据库
```bash
mysqldump -u ${username} -p ${databse} > mydatabase_backup.sql
```
- mysql命令导出表
```sql
use ${databasename};
select * from ${tablename} into outfile '${filename}';
```
