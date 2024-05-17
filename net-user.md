Adds or modifies user accounts, or displays user account information.

# Syntax
````
net user [<UserName> {<Password> | *} [<Options>]] [/domain]
net user [<UserName> {<Password> | *} /add [<Options>] [/domain]]
net user [<UserName> [/delete] [/domain]]
````

# Parameters
| Parameter     | Description   |
| ------------- | ------------- |
| &lt;UserName&gt;           | Specifies the name of the user account to add, delete, modify, or view. The name of the user account can have as many as 20 characters.  |
| &lt;Password&gt;           | Assigns or changes a password for the user's account. Type an asterisk (*) to produce a prompt for the password. The password is not displayed when the user types it at the password prompt.  |
| /domain              | Performs the operation on the domain controller in the computer's primary domain. |
| &lt;Options&gt;           | Specifies a command-line option. Refer to the next table for descriptions of the command-line option syntax.  |
| net help &lt;Command&gt;   | Displays help for the specified net command.  |
