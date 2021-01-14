There is a few different accounts that are used for SPM which require specific permissions.

### Windows (Service)
The account running the services requires access to the following directories

- C:\Program Files\Laim McKenzie\Snow Platform Monitor\Configuration
- C:\Program Files\Laim McKenzie\Snow Platform Monitor\Exports
- C:\Program Files\Laim McKenzie\Snow Platform Monitor\Logs

With the following permissions

- Read & execute
- List folder contents
- Read
- Write

### SQL
The SQL account used must have the following roles:

- Public
- db_datareader

Under the following databases:

- SnowLicenseManager
- SnowInventory
- msdb
- master
- model