Below is a list of current known issues

### MSDB Execute
**Error**: `The EXECUTE permission was denied on the object 'agent_datetime', database 'msdb', schema 'dbo'.`

To resolve this issue, please re-review the permissions required for the SQL user account.  In v1.1 the sql script for pulling some DUJ data was updated, and the account now requires execute permission against MSDB. 