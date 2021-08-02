Below is a list of current known issues

### MSDB Execute
**Error**: `The EXECUTE permission was denied on the object 'agent_datetime', database 'msdb', schema 'dbo'.`

To resolve this issue, please re-review the permissions required for the SQL user account.  In v1.1 the sql script for pulling some DUJ data was updated, and the account now requires execute permission against MSDB. 

### Schedule Ghosting
In Snow Platform Monitor v1.x (**v1.0.0 to 1.4.4**), the service will randomly ghost and stop sending data or attempting to run data retriever as the schedule *disappears*.  

As a result, in v2.x the Service has been removed and replaced with the Aggregator that is handled via a Windows Task Schedule for better reliability.  It is recommended that you update to v2.x as this issue will not be resolved as the service as been deprecated. 