The plugin uses some configuration parameters and you can set them using the  `Cake\Core\Configure` class, **before** loading the plugin.  
For example, you can do this at the bottom of the file `APP/config/app.php` of your application.

If you want to send backup files by email, remember to set up your application correctly so that it can send emails.  
For more information on how to configure your application, see the [Cookbook](https://book.cakephp.org/3.0/en/core-libraries/email.html#configuring-transports).

* [Configuration values](#configuration-values)
   * [Binaries](#binaries)

***

# Configuration values
**`DatabaseBackup.chmod`**
```php
Configure::write('DatabaseBackup.chmod', 0664);
```    
Setting `DatabaseBackup.chmod`, you can choose the permissions that will be applied to new backup files.  
Note that you must set an octal value. For more information, please refer to the [PHP manual](http://php.net/manual/en/function.chmod.php).  
Note that this works only on Unix systems.

**`DatabaseBackup.connection`**
```php
Configure::write('DatabaseBackup.connection', 'default');
```
Setting `DatabaseBackup.connection`, you can choose which database connection you want to use.  
For more information about database connections, please refer to the 
[Cookbook](http://book.cakephp.org/3.0/en/orm/database-basics.html#configuration).

**`DatabaseBackup.mailSender`**
```php
Configure::write('DatabaseBackup.mailSender', 'sender@example.it');
```
Setting `DatabaseBackup.mailSender`, you can choose the email address that will be the sender when you send the backup files via email.

**~~`DatabaseBackup.redirectStderrToDevNull`~~**  
~~_(from 2.1.1 version. Removed as of version 2.9.0)_~~
```php
Configure::write('DatabaseBackup.redirectStderrToDevNull', true);
```
~~Setting `DatabaseBackup.redirectStderrToDevNull`, you can choose if you want to redirects stderr to `/dev/null`. This suppresses the output of executed commands.~~

**`DatabaseBackup.target`**
```php
Configure::write('DatabaseBackup.target', ROOT . DS . 'backups');
```    
Setting `DatabaseBackup.target`, you can use another directory where the plugin will save backup files.

## Binaries
The plugin uses several binary files:
* `bzip2`
* `gzip`
* `mysql`
* `mysqldump`
* `sqlite3`

By default, all binaries will be detected automatically.
If a binary is not found or if you want to set a different path for the bynary, you can use these configuration values.

Just an example:
```php
Configure::write('DatabaseBackup.bin.bzip2', '/full/path/to/bzip2');
```
The same applies to all other binaries, just change the binary name shown in the example.