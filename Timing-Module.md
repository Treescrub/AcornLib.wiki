# Tasks

Tasks are objects that will execute a function at a given time.

### ScheduleTask
```Squirrel
int ScheduleTask(function func, float time, table|array args, bool absoluteTime = false, bool repeat = false)
```
Schedules a new task. 

*time* is the delay before *func* is called if *absoluteTime* is false. If *absoluteTime* is true, *time* will be considered as an absolute time instead of a relative time.

If *args* is a table, the task will call *func* with the key/value pairs of *args* in *func*'s scope (e.g. if *args* contains a key *argKey*, *func* can access the key/value as if it was a global variable). If *args* is an array, the task will call *func* with the values in the array. 

If *repeat* is true, the task will repeat itself instead of being removed.

If *absoluteTime* and *repeat* are both true the task will wait until the time is reached and then call *func* every tick.

Returns a task ID that corresponds to the new task. Pass this ID to *CancelTask* to cancel the task.

### CancelTask
```Squirrel
bool CancelTask(int id)
```
Cancels the task that corresponds to the given ID.

Returns true if the task exists and was successfully cancelled, false otherwise.

### DoNextTick
```Squirrel
int DoNextTick(function func, table|array args)
```
Schedules a task to occur on the next tick.

Returns the task ID.

# Tick Functions

Tick functions are functions that are called every game tick.

### RegisterTickFunction
```Squirrel
int RegisterTickFunction(function func(), table scope = null)
```
Registers a new tick function.

If *scope* is provided, *func* will be copied and bound to *scope*.

NOT CURRENTLY ACCURATE, FIX ME: Returns an ID that represents the registered tick function. Pass this ID to RemoveTickFunction to remove the tick function.

### RemoveTickFunction
NOT CURRENTLY ACCURATE, FIX ME:
```Squirrel
bool RemoveTickFunction(int id)
```
Removes the tick function that is represented by *id*.

Returns true if *id* corresponds to an active tick function and was removed, false otherwise.