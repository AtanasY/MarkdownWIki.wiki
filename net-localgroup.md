Adds, displays, or modifies local groups. Used without parameters, net localgroup displays the name of the server and the names of local groups on the computer.

# Syntax
````
net localgroup [<GroupName> [/comment:"<Text>"]] [/domain]
net localgroup [<GroupName> {/add [/comment:"<Text>"] | /delete} [/domain]
net localgroup [<GroupName> <Name> […] {/add |  /delete} [/domain]
````

# Parameters
| Parameter     | Description   |
| ------------- | ------------- |
| &lt;GroupName&gt;            | Specifies the name of the local group to add, expand, or delete. Used without additional parameters, **net localgroup <**GroupName> displays a list of users or global groups in a local group.  |
| /comment:"&lt;Text&gt;"            | Adds a comment for a new or existing group. The comment can contain up to 256 characters. Enclose the text in quotation marks.  |
| /domain            | Performs the operation on the primary domain controller of the current domain. Otherwise, the operation is performed on the local computer.  |
| &lt;Name&gt;[...]            | Lists one or more user names or group names to add or remove from a local group.  |
| /add            | Adds a global group name or user name to a local group. You must first establish an account for users or global groups before you can add it to a local group with this command.  |
| /delete            | Removes a group name or user name from a local group.  |
| net help &lt;Command&gt;            | Displays help for the specified net command.  |