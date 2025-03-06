As we should know, it is never enough to just create a local backup (as this plugin does).  
Instead, **it is necessary to also create a copy of the backup, to be stored elsewhere** (for example an external disk) or better if remotely (another machine or an external server).

Since the PHP functions for the filesystem also work perfectly with the ftp protocol, this guide is also valid for creating the copy on another directory or better on a remote ftp server.

We will integrate two commands into our app:
1) one that takes care of exporting the backup and making a copy of it on a remote ftp server;
2) one that takes care of rotating both the backups on the same machine and the copies store in the remote server.

In both cases, therefore, we will not use commands directly provided by the plugin, but as mentioned we will implement our own, more effective and customizable according to needs.
The second command is essential to maintain only a limited number of backups and copies.

In my specific case, I perform 5 backups per day of the same database.
So I can safely make sure that the second command, which as mentioned will rotate backups and their copies, is instead executed once a day (it is sufficient). Obviously nothing prevents me from doing everything with a single command, but this setup (two separate commands) is better suited to my case, in addition to allowing me to keep the code separate and tidy (and to write more efficient tests).

The example will use the [Filesystem](https://symfony.com/doc/current/components/filesystem.html) and [Finder](https://symfony.com/doc/current/components/finder.html) components provided by Symfony.

It will also use the `DatabaseBackup.copyDirTarget` configuration, which must be set elsewhere, for example:
```php
Configure::write('DatabaseBackup.copyDirTarget', 'ftp://username:password@example.com:21/my/target/copy/dir');
```
It can also be the path of a simple directory (for example an external disk), but if it contains the authentication data to an FTP server as plain text (as in my case), **it is best to set this configuration in a safe place**.

```src/Command/ExportBackupCommand.php```:
```php
<?php
declare(strict_types=1);

namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;
use Cake\Core\Configure;
use Cake\I18n\DateTime;
use DatabaseBackup\Utility\BackupExport;
use Exception;
use Symfony\Component\Filesystem\Filesystem;

/**
 * ExportBackupCommand.
 *
 * Export a database backup and create a copy of it.
 */
class ExportBackupCommand extends Command
{
    /**
     * @inheritDoc
     */
    public function execute(Arguments $args, ConsoleIo $io): void
    {
        $BackupExport = new BackupExport();
        try {
            /** @var string $backup */
            $backup = $BackupExport
                ->compression('gzip')
                ->export();
        } catch (Exception $e) {
            $io->abort('`BackupExport` failed with message: "' . $e->getMessage() . '"');
        }

        $io->verbose('Created `' . basename($backup) . '` backup file');

        /** @see config/climat.php */
        $copyDirTarget = rtrim(Configure::readOrFail('DatabaseBackup.copyDirTarget'), DS);

        $Filesystem = new Filesystem();
        try {
            $Filesystem->copy($backup, $copyDirTarget . DS . basename($backup));
        } catch (Exception $e) {
            $io->abort('File copy failed with message: "' . $e->getMessage() . '"');
        }

        $io->verbose('File `' . basename($backup) . '` copied to `' . $copyDirTarget . '`');
    }
}
```
