Before opening an issue, check this list of common issues.

Also, make sure [you have configured the plugin correctly](https://github.com/mirko-pagliai/cakephp-database-backup/wiki/Configuration).

## `LOCK TABLES` permission

When exporting, an error similar to this occurs:

```
mysqldump: Got error: 1044: "Access denied for user 'myuser'@'localhost' to database 'mydb'" when using LOCK TABLES
```
The user accessing the database must have the correct permissions, depending on the driver you're using.

In this specific case, for `mysql` the user must have the `LOCK TABLES` permission.