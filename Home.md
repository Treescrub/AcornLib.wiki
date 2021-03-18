Welcome to the AcornLib wiki!

### List of modules

| Module | Description |
| :-: |:--|
| [Logger](https://github.com/Treescrub/AcornLib/wiki/Logger-Module) | Smarter logging beyond just printl |
| [Timing](https://github.com/Treescrub/AcornLib/wiki/Timing-Module) | Execute functions in the future and have a function called every game tick |
| [Callbacks](https://github.com/Treescrub/AcornLib/wiki/Callbacks-Module) | Register callbacks for player key presses |
| [Constants](https://github.com/Treescrub/AcornLib/blob/master/AcornLib/constants.nut) | Tables with various constant values |
| [Chat Commands](https://github.com/Treescrub/AcornLib/wiki/Chat-Commands-Module) | Create chat commands |
| [Convars](https://github.com/Treescrub/AcornLib/wiki/Convars-Module) | Create custom convars and listen for changes in convars |

Example modules/scripts can be found in the [examples folder](https://github.com/Treescrub/AcornLib/tree/master/examples)

All function declarations follow the format:
```Squirrel
return_type functionName(arguments)
```

Function callback arguments will describe the arguments they are passed
```Squirrel
void SomeFunc(function funcArg(bool thing, string other_thing), array otherArg)
```