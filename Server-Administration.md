To backup:
```
pg_dump -U kde -h localhost kde >> "kde-db-backup-$(date '+%Y-%m-%d %H:%M:%S').sql"
```