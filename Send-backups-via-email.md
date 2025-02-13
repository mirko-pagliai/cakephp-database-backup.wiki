Up until version `2.13.3`, the plugin offered various possibilities to send the created backup files via email.  
All of these (classes, methods, options) **have been deprecated** with version `2.13.4` and **removed** with version `2.14.0`.

## Why this?

This plugin was born to allow me to quickly perform and manage my MySql database backups.  
Over time the plugin has expanded, offering both universal functions always related to backups (for example supporting Postgres and Sqlite, which I do not use), and extra functions such as sending by sending.  
Time is short, the desire to continue the development of this plugin (that is updated, functional, correctly written and fast) is strong, for this reason I decided to remove any extra functionality not strictly related to making a backup and delegate these to the end user (who can implement them independently).  
**Sorry**.