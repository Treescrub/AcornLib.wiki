### RegisterCommand
```Squirrel
void RegisterCommand(string command, function func(entity ent, array[string] args, string rawInput), table scope = null)
```
Registers a chat command. If the command already exists, it is replaced.

When a player sends a message that matches *command*, *func* will be called. Command arguments are separated by whitespace. If you want to group text that contains whitespace into one argument, surround it with double quotes (").

*func* is copied and bound to the root table or *scope* if specified.

### RemoveCommand
```Squirrel
bool RemoveCommand(string command)
```
Removes the specified chat command.

Returns true if the command exists and was successfully removed, false otherwise.

