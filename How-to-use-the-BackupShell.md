`BackupShell` is a shell to handle database backups.  
For help on shell, run it with the option `--help`:

    $ bin/cake backup -h

***

    Usage:
    cake backup [subcommand] [-h] [-q] [-v]
    
    Subcommands:
    
    delete_all  Cancella tutti i backup del database
    export      Esporta un backup del database
    import      Importa un backup del database
    index       Elenca i backup del database
    rotate      Ruota i backup
    send        Invia un backup del database tramite mail


**NOTE**: ***starting from the `2.6` version***, the `BackupShell` class has been replaced by a group of consolle commands. Every previous subcommand is now a self-contained `Command` class.

So, these are the new available commands:

    Available Commands:

    - database_backup.delete_all
    - database_backup.export
    - database_backup.import
    - database_backup.index
    - database_backup.rotate
    - database_backup.send


* [Subcommands](#subcommands)
   * [delete_all](#delete_all)
   * [index](#index)
   * [export](#export)
   * [import](#import)
   * [rotate](#rotate)
   * [send](#send)

***

# Subcommands
## `delete_all`
Deletes all database backups.

**Usage:**

    cake database_backup.backup delete_all [-h] [-q] [-v]

## `index`
Lists database backups.

**Usage:**

    cake database_backup.backup index [-h] [-q] [-v]

**Example:**

    $ bin/cake backup index

    Backup files found: 2
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | Filename                                  | Extension | Compression | Size      | Datetime        |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | backup_mirkopagliai_20161113110419.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 11:04 |
    | backup_mirkopagliai_20161113110414.sql    | sql       | none        | 150,93 KB | 13/11/16, 11:04 |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+

***

## `export`
Exports a database backup.

**Usage:**

    cake database_backup.backup export [options]

**Options:**

    --compression, -c  Compression type. By default, no compression will be
                    used (choices: gzip|bzip2|none)
    --filename, -f     Filename. It can be an absolute path and may contain
                    patterns. The compression type will be automatically
                    setted
    --rotate, -r       Rotates backups. You have to indicate the number of
                    backups you want to keep. So, it will delete all
                    backups that are older. By default, no backup will be
                    deleted
    --send, -s         Sends the backup file via email. You have to indicate
                   the recipient's email address


**Example:**

    $ bin/cake backup export -c gzip

    Backup `backups/backup_mirkopagliai_20161113165059.sql.gz` has been exported

***

## `import`
Imports a database backup.

**Usage:**

    cake database_backup.backup import [-h] [-q] [-v] <filename>

**Arguments:**

    filename  Filename. It can be an absolute path

**Example:**

    $ bin/cake backup index

    Backup files found: 3
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | Filename                                  | Extension | Compression | Size      | Datetime        |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | backup_mirkopagliai_20161113165059.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 16:50 |
    | backup_mirkopagliai_20161113110419.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 11:04 |
    | backup_mirkopagliai_20161113110414.sql    | sql       | none        | 150,93 KB | 13/11/16, 11:04 |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+

    $ bin/cake backup import backup_mirkopagliai_20161113165059.sql.gz

    Backup `backups/backup_mirkopagliai_20161113165059.sql.gz` has been imported

***

## `rotate`
Rotates backups.

**Usage:**

    cake database_backup.backup rotate [-h] [-q] [-v] <keep>

**Arguments:**

    keep  Number of backups you want to keep. So, it will delete all backups
        that are older

**Example:**

    $ bin/cake backup index

    Backup files found: 3
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | Filename                                  | Extension | Compression | Size      | Datetime        |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | backup_mirkopagliai_20161113165059.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 16:50 |
    | backup_mirkopagliai_20161113110419.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 11:04 |
    | backup_mirkopagliai_20161113110414.sql    | sql       | none        | 150,93 KB | 13/11/16, 11:04 |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+

    $ bin/cake backup rotate 1

    Deleted backup files: 2

***

## `send`
Sends a backup file via email.

**Usage:**

    cake database_backup.backup send [-h] [-q] [-v] <filename> <recipient>

**Arguments:**

    filename  Filename. It can be an absolute path
    recipient  Recipient's email address

**Example:**

    $ bin/cake backup index

    Backup files found: 3
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | Filename                                  | Extension | Compression | Size      | Datetime        |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+
    | backup_mirkopagliai_20161113165059.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 16:50 |
    | backup_mirkopagliai_20161113110419.sql.gz | sql.gz    | gzip        | 51,05 KB  | 13/11/16, 11:04 |
    | backup_mirkopagliai_20161113110414.sql    | sql       | none        | 150,93 KB | 13/11/16, 11:04 |
    +-------------------------------------------+-----------+-------------+-----------+-----------------+

    $ bin/cake backup send backup_mirkopagliai_20161113110414.sql mymail@example.com

    Backup `backup_mirkopagliai_20161113110414.sql` was sent via mail
