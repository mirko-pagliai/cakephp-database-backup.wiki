`BackupManager` is an utility to manage database backups.

    DatabaseBackup\Utility\BackupManager

**Note**: since _1.1.0_ version, all methods belonging to the `BackupManager` class are no longer static.

* [Methods](#methods)
   * [delete()](#delete)
   * [deleteAll()](#deleteAll)
   * [index()](#index)
   * [rotate()](#rotate)
   * [send()](#send)

***

# Methods
## `delete()`
    delete(string $filename)

It deletes a backup file.

**Parameters for `delete()`**  
*string $filename*  
Filename of the backup that you want to delete. The path can be relative to the backup directory.

***

## `deleteAll()`
    deleteAll()

It deletes all backup files.

***

## `index()`
    index()

It returns a list of database backups.  
Note that it lists only the backups in the backup directory.

Backups are returned as an array of entities. Example:

        (int) 0 => object(Cake\ORM\Entity) {
                'filename' => 'backup.sql.gz',
                'extension' => 'sql.gz',
                'compression' => 'gzip',
                'size' => (int) 433,
                'datetime' => object(Cake\I18n\FrozenTime) {

                        'time' => '2017-06-06T13:08:53+00:00',
                        'timezone' => 'UTC',
                        'fixedNowTime' => false

                },
                '[new]' => true,
                '[accessible]' => [
                        '*' => true
                ],
                '[dirty]' => [
                        'filename' => true,
                        'extension' => true,
                        'compression' => true,
                        'size' => true,
                        'datetime' => true
                ],
                '[original]' => [],
                '[virtual]' => [],
                '[errors]' => [],
                '[invalid]' => [],
                '[repository]' => null

        },

***

## `rotate()`
    rotate(int $rotate)

It rotates backups.  
You must indicate the number of backups you want to keep. So, it will delete all backups that are older.

**Parameters for `rotate()`**  
*int $rotate*  
Number of backups that you want to keep

***

## `send()`
    send(string $filename, string $to)

It sends a backup file via email.

**Parameters for `send()`**  
*string $filename*  
Filename of the backup that you want to send via email. The path can be relative to the backup directory.  
*string $recipient*  
Recipient's email address