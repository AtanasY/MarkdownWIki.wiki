Displays user, group and privileges information for the user who is currently logged on to the local system. If used without parameters, whoami displays the current domain and user name.

# Syntax
````
whoami [/upn | /fqdn | /logonid]
whoami {[/user] [/groups] [/priv]} [/fo <Format>] [/nh]
whoami /all [/fo <Format>] [/nh]
````

# Parameters
| Parameter     | Description   |
| ------------- | ------------- |
| /upn            | Displays the user name in user principal name (UPN) format. |
| /fqdn            | Displays the user name in fully qualified domain name (FQDN) format.  |
| /logonid            | Displays the logon ID of the current user.  |
| /user            | Displays the current domain and user name and the security identifier (SID).  |
| /groups            | Displays the user groups to which the current user belongs.  |
| /priv            | Displays the security privileges of the current user.  |
| /fo &lt;Format&gt;            | Specifies the output format with one of the following values: <ul><li>TABLE - Displays output in a table.</li><li>LIST - Displays outpout in a list.</li><li>CSV - Displays output in comma-separated values (.csv) format</li>  |
| /all            | Displays all information in the current access token, including the current user name, security identifiers (SID), privileges, and groups that the current user belongs to.  |
| /nh            | Specifies that the column header should not be displayed in the output. This is valid only for table and CSV formats.  |
| /?            | Displays help at the command prompt.  |