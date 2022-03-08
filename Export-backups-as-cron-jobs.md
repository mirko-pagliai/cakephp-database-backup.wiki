You can schedule backups by running the plugin shell as cron job.

Please refer to:
* [How to use the BackupShell](https://github.com/mirko-pagliai/cakephp-database-backup/wiki/How-to-use-the-BackupShell), to know how to use the shell
* [Running Shells as Cron Jobs](http://book.cakephp.org/3.0/en/console-and-shells/cron-jobs.html), from the CakePHP cookbook

Example.  

    0 3 * * 1-5 cd /var/www/mysite && bin/cake database_backup.export --compression gzip --rotate 10 --send mymail@example.com # Backup for mysite

* the backup runs every day from Monday to Friday, at 3 am;
* the backup will be compressed with gzip;
* only the last 10 backups will be kept;
* after export, the backup will be sent to `mymail@example.com`.