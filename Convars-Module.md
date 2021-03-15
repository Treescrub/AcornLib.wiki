# Custom Convar Creation

### AddCustomConvar
```Squirrel
void AddCustomConvar(string convarName, string defaultValue)
```
Creates a new convar using *setinfo*. 

There is no check for the existence of the convar, so it might overwrite a previous custom convar.

# Convar Listeners

### AddConvarListener
```Squirrel
int|bool AddConvarListener(string convarName, function func(string convarName, string oldValue, string newValue), table scope = null)
```
Adds a new listener that calls *func* whenever the convar changes.

Returns a unique id that corresponds to the listener if successful, returns false otherwise.

### RemoveConvarListener
```Squirrel
bool RemoveConvarListener(int id)
```
Removes the convar listener that corresponds to the provided id.

Returns removal success.