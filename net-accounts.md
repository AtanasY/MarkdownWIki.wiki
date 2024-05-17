Displays a list of currently running processes on the local computer or on a remote computer. Tasklist replaces the tlist tool.

# Syntax
````
tasklist [/s <Computer> [/u [<Domain>\]<UserName> [/p <Password>]]] [{/m <Module> | /svc | /v}] [/fo {table | list | csv}] [/nh] [/fi <Filter> [/fi <Filter> [ ... ]]]
````

# Parameters
| Parameter     | Description   |
| ------------- | ------------- |
| /s &lt;Computer&gt;            | Specifies the name or IP address of a remote computer (do not use backslashes). The default is the local computer.  |
| /u [&lt;Domain&gt;&bsol;]&lt;UserName&gt;     | Runs the command with the account permissions of the user who is specified by UserName or Domain\UserName. /u can be specified only if /s is specified. The default is the permissions of the user who is currently logged on to the computer that is issuing the command.|
| /p  &lt;Password&gt;     | Specifies the password of the user account that is specified in the /u parameter.  |
| /m &lt;Module&gt;            | Lists all tasks with DLL modules loaded that match the given pattern name. If the module name is not specified, this option displays all modules loaded by each task.  |
| /svc            | Lists all the service information for each process without truncation. Valid when the /fo parameter is set to table.  |
| /v            | Displays verbose task information in the output. For complete verbose output without truncation, use /v and /svc together.  |
| /fo  {table &#124; list &#124; csv}        | Specifies the format to use for the output. Valid values are table, list, and csv. The default format for output is table.  |
| /nh            | Suppresses column headers in the output. Valid when the /fo parameter is set to table or csv.  |
| /fi  &lt;Filter&gt;            | Specifies the types of processes to include in or exclude from the query. See the following table for valid filter names, operators, and values.  |
| /?            | Displays help at the command prompt.  |