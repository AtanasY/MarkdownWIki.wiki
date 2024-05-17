Displays detailed configuration information about a computer and its operating system, including operating system configuration, security information, product ID, and hardware properties (such as RAM, disk space, and network cards).

# Syntax
````
systeminfo [/s <computer> [/u <domain>\<username> [/p <password>]]] [/fo {TABLE | LIST | CSV}] [/nh]
````

# Parameters
| Parameter     | Description   |
| ------------- | ------------- |
| /s            | Specifies the name or IP address of a remote computer (do not use backslashes). The default is the local computer.  |
| /u            | Runs the command with the account permissions of the specified user account. If /u is not specified, this command uses the permissions of the user who is currently logged on to the computer that is issuing the command.  |
| /p            | Specifies the password of the user account that is specified in the /u parameter.  |
| /fo           |  |
| /nh           | Suppresses column headers in the output. Valid when the /fo parameter is set to TABLE or CSV.  |
| /?            | Displays help at the command prompt.  |