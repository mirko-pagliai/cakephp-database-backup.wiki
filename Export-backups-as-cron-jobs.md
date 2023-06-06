You can schedule backups by running the plugin shell as cron job.

Please refer to:
* [How to use the BackupShell](https://github.com/mirko-pagliai/cakephp-database-backup/wiki/How-to-use-the-BackupShell), to know how to use the shell
* [Running Shells as Cron Jobs](https://book.cakephp.org/4/en/console-commands/cron-jobs.html#running-shells-as-cron-jobs), from the CakePHP cookbook

Example.  

    0 3 * * 1-5 cd /var/www/mysite && bin/cake database_backup.export --compression gzip --rotate 10 --send mymail@example.com --timeout 120 # Backup for mysite

* the backup runs every day from Monday to Friday, at 3 am;
* the backup will be compressed with gzip;
* only the last 10 backups will be kept;
* after export, the backup will be sent to `mymail@example.com`;
* the timeout for shell commands is 120 seconds.