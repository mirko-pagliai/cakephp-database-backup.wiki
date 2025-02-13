Up until version `2.13.3`, the plugin offered various possibilities to send the created backup files via email.  
All of these (classes, methods, options) **have been deprecated** with version `2.13.4` and **removed** with version `2.14.0`.

## Why were they deprecated?

This plugin was born to allow me to quickly perform and manage my MySql database backups.  
Over time the plugin has expanded, offering both universal functions always related to backups (for example supporting Postgres and Sqlite, which I do not use), and extra functions such as sending by sending.  
Time is short, the desire to continue the development of this plugin (that is updated, functional, correctly written and fast) is strong, for this reason I decided to remove any extra functionality not strictly related to making a backup and delegate these to the end user (who can implement them independently).  
**Sorry**.

## Send backup via email

Let's see how to implement a method that takes care of creating a backup and sending it via email.

```php
public function sendBackupWithMail(): void
{
    /**
     * First I create a backup normally.
     * `$filename` will be the full path to the created backup.
     * @see https://github.com/mirko-pagliai/cakephp-database-backup/wiki/How-to-use-the-BackupExport-utility
     */
    $BackupExport = new BackupExport();
    $BackupExport->compression('gzip');
    $filename = $BackupExport->export();

    /**
     * Now I create a `Mailer` instance, which will take care of sending the email.
     * @see https://book.cakephp.org/5/en/core-libraries/email.html#namespace-Cake\Mailer
     */
    $Mailer = new Mailer();
    $Mailer
        ->setFrom('sender@example.com')
        ->setTo('ercipient@example.com')
        ->setSubject('This mail contains my backup')
        ->setAttachments([
            basename($filename) => ['file' => $filename, 'mimetype' => mime_content_type($filename)],
        ])
        ->send();
}
```

Please refer to the `Mailer` class described in the [CakePHP documentation](https://book.cakephp.org/5/en/core-libraries/email.html).