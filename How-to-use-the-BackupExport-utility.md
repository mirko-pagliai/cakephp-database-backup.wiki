`DatabaseBackup\Utility\BackupExport` is an utility to export databases.

* [Basic operation](#basic-operation)
* [Optional methods](#optional-methods)
   * [compression()](#compression)
   * [filename()](#filename)
   * [rotate()](#rotate)
   * [send()](#send)
* [Export the database](#export-the-database)
   * [export()](#export)

***

# Basic operation
To export a database, you have to follow three steps:

**1) Instantiate the class**  
Example:

```php
$backup = new BackupExport();
```
**2) Call one (or more) optional methods**  
Example:
```php
$backup = new BackupExport();
$backup->compression('gzip');
$backup->send('mymail@example.com');
```
Note that all these methods are **optional**.  
See the [methods list](#optional-methods) below.

**3) Export the database, calling the `export()` method**  
Example:
```php
$backup = new BackupExport();
$backup->compression('gzip');
$backup->send('mymail@example.com');
$filename = $backup->export();
```
Note that the `export()` method returns the path of the backup.  
See [how to use the `export()` method](#export) below.

# Optional methods
You can call one (or more) optional methods.

## `compression()`
```php
compression($compression)
```
Sets the compression.

**Parameters for `compression()`**  
*bool|string $compression*  
Compression. Supported values are `bzip2`, `gzip` and `false` (if you don't want to use compression).

***

## `filename()`
```php
filename($filename)
```
It sets the filename.  
Note that using this method, the compression type will be automatically setted by the filename.

**Parameters for `filename()`**  
*string $filename*  
Filename. It can be an absolute path and may contain patterns.

Patterns are `{$DATABASE}` (database name), `{$DATETIME}` (datetime), `{$HOSTNAME}` (hostname) and `{$TIMESTAMP}` (timestamp).

***

## `rotate()`
```php
rotate($rotate)
```
It sets the number of backups you want to keep. So, it will delete all backups that are older.  
See also [BackupManager::rotate()](https://github.com/mirko-pagliai/cakephp-database-backup/wiki/How-to-uses-the-BackupManager-utility#rotate).

**Parameters for `rotate()`**
*int $rotate*  
Number of backups you want to keep.

***

## `send()`
```php
send($recipient)
```
It sets the recipient's email address to send the backup file via mail.

**Parameters for `send()`**  
*bool|string $recipient*  
Recipient's email address or `false` to disable.

*** 
# Export the database
## `export()`
```php
export()
```
It exports the database and returns its path.