数据库有Oracle和PostgreSQL

1. Oracle使用的命令是Imp和Exp

shell：
```
exp ${DB_USER}/${DB_PASS} file=${DMPFILE_NAME} OWNER=${DBA_USER} GRANTS=n DIRECT=Y LOG=${LOGFILE}
```
bat：
```
SET SQLPASS=!USER!/!PASS!@!URl/ORCL
exp !SQLPASS! file=!DMPFILE! statistics=none log=!DMPLOG!

imp !SQLPASS! file=!DMPFILE! log=!DMPLOG! fromuser=!USER! touser=!USER! tables=!TABLE_NAME! ignore=y
```