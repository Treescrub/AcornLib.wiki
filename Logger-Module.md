### DOCUMENTATION NOTE

Any parameters named *scriptOverride* are optional arguments that will cause the function to affect the specified script's log settings instead of the current script's log settings.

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

## Logging functions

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

### Log

If you want to log at any level, you can use the Log function.

```Squirrel
void Log(string message, int level)
```


# Modifying log levels

### SetLevel
```Squirrel
void SetLevel(int level, string scriptOverride = null)
```
Sets the logging level of the current script.

### AddLevel
```Squirrel
void AddLevel(string levelName, int levelValue)
```
Adds a new custom log level. The new log level will be available in the LogLevel table.

# Log locations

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
Sets the logging location of the current script.

You can bitwise OR the different location values (e.g. LogLocation.CONSOLE | LogLocation.ERROR) to output in multiple locations.

# Log time types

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
Sets the log timestamp type of the current script.

# Log files

Logging to a file can be enabled, but should be kept to only necessary logs (i.e. fatal errors) to reduce file accesses.

### SetFileLevel
```Squirrel
void SetFileLevel(int level, string scriptOverride = null)
```
Sets the level at which log messages will be logged to a file or file buffer.

### EnableLogFile
```Squirrel
void EnableLogFile(string scriptOverride = null)
```
Enable logging to a file.

### DisableLogFile
```Squirrel
void DisableLogFile(string scriptOverride = null)
```
Disable logging to a file.

### SetLogFileEnabled
```Squirrel
void SetLogFileEnabled(bool value, string scriptOverride = null)
```
Enables/disables logging to a file depending on *value*.

### SetFileBufferSize
```Squirrel
void SetFileBufferSize(int size, string scriptOverride = null)
```
Sets the size of the file buffer (i.e. how many messages at once will be stored in a buffer).

### FlushFileBuffer
```Squirrel
void FlushFileBuffer(string scriptOverride = null)
```
Immediately flushes the file buffer (i.e. immediately writes all messages currently in the file buffer to a file).
