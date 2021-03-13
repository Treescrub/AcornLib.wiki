# Logging messages

The logger module uses distinct logging priority levels to determine when a log call should actually log the message.

The following table shows the base log level names and priority values.

| Level Name | Value |
| :-: |:-:|
| OFF | 0 |
| FATAL | 100 |
| ERROR | 200 |
| WARN | 300 |
| INFO | 400 |
| TRACE | 500 |
| DEBUG | 600 |
| ALL | 2147483647 |

If the log level is set for a script and a higher level log function is called (e.g. script log level is INFO, and the TRACE log function is called), the message is not logged.

## Log functions

These functions log the provided message if the log level allows it.

```Squirrel
void Fatal(string message)
```
```Squirrel
void Error(string message)
```
```Squirrel
void Warn(string message)
```
```Squirrel
void Info(string message)
```
```Squirrel
void Trace(string message)
```
```Squirrel
void Debug(string message)
```
```Squirrel
void All(string message)
```

# Modifying log levels

### SetLevel
```Squirrel
void SetLevel(int level, string scriptOverride = null)
```
Sets the logging level of the current script if *scriptOverride* is not specified, or sets the logging level of the *scriptOverride* script.

### AddLevel
```Squirrel
void AddLevel(string levelName, int levelValue)
```
Adds a new custom log level.

# Logging locations

The log output can be printed in three different locations.

| Location | Value |
| :-: |:-:|
| CONSOLE | 1 |
| ERROR | 2 |
| CHAT | 4 |

CONSOLE uses *printl* to print the message in the developer console.

ERROR uses *error* to print the message to the console through the standard error output.

CHAT uses *ClientPrint* to print the message to the chat box of all players.

### SetLocation
```Squirrel
void SetLocation(int location, string scriptOverride = null)
```
Sets the logging location of the current script if *scriptOverride* is not specified, or sets the logging location of the *scriptOverride* script.

You can bitwise OR the different location values (e.g. logger.CONSOLE | logger.ERROR) to output in multiple locations.

# Logging time type

The log timestamp can be set to use the server map timer (i.e. Time()) or the clock time of the server.

| Time Type | Value |
| :-: |:-:|
| NONE | 0 |
| MAP | 1 |
| CLOCK | 2 |

### SetTimeType
```Squirrel
void SetTimeType(int timeType, string scriptOverride = null)
```
Sets the log timestamp type of the current script if *scriptOverride* is not specified, or sets the log timestamp type of the *scriptOverride* script.

# Log files

Logging to a file can be enabled, but should be kept to only necessary logs (i.e. fatal errors) to reduce file accesses.