There is a few different accounts that are used for SPM which require specific permissions.

**Note:** You can provide the Running Account with Administrator rights on all of the relevant servers and it will work out of the box.  The below is merely for those who have high-security controls and require specific permissions.  Using non-administrator accounts is not tested, and may return questionable results. 

## Windows (Service [v1.x] and Aggregator [v2.x])
### Directory Permissions (Required)
The account running the service [v1.x] or aggregator [v2.x] requires access to the following directories on the installed device

| Path                                                                              | Permissions                                       | Location                | Destination             |
|-----------------------------------------------------------------------------------|---------------------------------------------------|-------------------------|-------------------------|
| \\hostname\drive$\Program Files\Snow Software\Snow Inventory\Server\Incoming\data\processing | Read                                              | SPM Installation Server | Inventory Server*        |
| C:\Program Files\Laim McKenzie\Snow Platform Monitor\Configuration                | Read & execute, List folder contents, Read, Write | SPM Installation Server | SPM Installation Server |
| C:\Program Files\Laim McKenzie\Snow Platform Monitor\Exports                      | Read & execute, List folder contents, Read, Write | SPM Installation Server | SPM Installation Server |
| C:\Program Files\Laim McKenzie\Snow Platform Monitor\Logs                       | Read & execute, List folder contents, Read, Write | SPM Installation Server | SPM Installation Server |
| C:\Program Files\Laim McKenzie\Snow Platform Monitor\Resources                       | Read & execute, List folder contents, Read, Write | SPM Installation Server | SPM Installation Server |

For example, if you have SPM installed on SERVER001 but your inventory is SERVER002, the account running the service [v1.x] or aggregator [v2.x] must be able to read the directory using \\hostname\drive$\ from the SPM server.

### Additional Permissions (Optional)
If you wish to collection the Server Services or Service Storage, you will need permissions for the following

- Service Control Manager on License Manager and Inventory Server
- WMI (specifically Win32_LogicalDisk) via System Management

It is advised to use an account that has Administrator privileges on all Snow servers for best results, however if you wish to not use Administrator please review [this documentation](https://doc.spotlightcloud.io/monitoring-windows/connection/wmi/wmi-minimumpermissions/).  

## SQL
The SQL account used must have the following roles:

- Public
- db_datareader

Under the following databases:

- SnowLicenseManager
- SnowInventory
- msdb
- master
- model

As well as **EXECUTE** permissions on msdb for `agent_datetime` usage.  If you're unsure how to assign execute permissions to an account please view this [answer](https://stackoverflow.com/a/38768906) on stackoverflow. 