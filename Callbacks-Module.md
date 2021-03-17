### RegisterKeyCallback
```Squirrel
int RegisterKeyCallback(function func(entity player, int keyState), int key, table scope = null)
```
Registers a function to be called when any player is starting to press the key, holding the key, or releasing the key.

Returns an ID that identifies the registered callback.

### RemoveKeyCallback
```Squirrel
bool RemoveKeyCallback(int id)
```
Removes the callback that corresponds to *id*.

Returns success.