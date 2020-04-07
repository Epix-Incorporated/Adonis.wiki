In Adonis, the "service" variable is a metatable containing many functions and variables used by both the server and client. The service table for the client is nearly identical to the service table for the server with the exception of a few variables added by either the client or server during loading. 

If an index is requested from the service table (eg. service.Players) it will first check if it contains the requested index. If it does not contain the requested index, the it will query game:GetService(index) and return the result instead. This offers a slightly quicker alternative to typing game:GetService() when getting a ROBLOX service. 


# Special Functions & Variables
The following is a list of functions and variables that can be found in the service metatable.

Note that ... implies user defined arguments that are not necessarily required to use a function or used directly by the function. This is almost always arguments to be passed to a user defined function. 

## TrackTask(Name, Function, ...)
Creates a new Adonis-tracked "task" thread. If Name starts with "Thread:" Adonis will create the task as a coroutine, otherwise TrackTask will yield until function completion. TrackTask will pass ... as arguments to the specified task function and will return the result.

```Lua
--// Add existing players in case some are already in the server
for index,player in next,service.Players:GetPlayers() do
	service.TrackTask("Thread: LoadPlayer ".. tostring(player.Name), server.Core.LoadExistingPlayer, player);
end
```
### EventTask(Name, Function)
Creates a special function that can be called by an event to spawn a new task each time the event fires.

```Lua
service.Players.PlayerAdded:Connect(service.EventTask("PlayerAdded", server.Process.PlayerAdded))
```

## GetTasks()
Returns a table containing currently tracked tasks.

## Events
Acts as a proxy to service.GetEvent(EventName) which will return a special event object for EventName.

The event object contains methods like :Connect(function), :Fire(...), and :Wait()

### :Connect(function)
Will attach a user specified function to the event. When :Fire(...) is called, the arguments passed to :Fire(...) will be passed to the attached function.

### :Fire(...)
Runs all functions attached to the event and passes ... to them.

### :Wait()
Waits for the event to fire once. Will return whatever arguments :Fire(...) sent. Yields.

### Adonis Events
Adonis has a number of custom events that can be used by plugins or Adonis itself. 

Events List:
```
--// SERVER
CommandRan(Player, Message, MatchedString, Args, CommandTable, CommandIndex, Success, Error, isSystem)
CustomChat(Player, Message, Mode)
PlayerChatted(Player, Message)
PlayerAdded(Player)
PlayerRemoving(Player)
CharacterAdded(Player)
NetworkAdded(NetworkClient)
NetworkRemoved(NetworkClient)
LogAdded(LogType, Log, LogTable)

ObjectAdded(Object) --// Currently Disabled
ObjectRemoved(Object) --// Currently Disabled
Output(Message, Type) --// LogService output; Currently Disabled
ErrorMessage(Message, Trace, Script) --// LogService ErrorMessage; Currently Disabled

--// CLIENT

```

Example:
```Lua
--// Connect to the LogAdded event
service.Events.LogAdded:Connect(function(LogType, Log, LogTable)
	print("New "... LogType .." log: ".. Log.Text .. " - " .. Log.Desc)
end)

--// Wait for a log to be added
local LogType, Log, LogTable = service.Events.LogAdded:Wait()

--// Fire the LogAdded event
service.Events.LogAdded:Fire("Command", {Text = "Player1: :ff me", Desc = "Player1 ran a command"}, server.Logs.Commands)

--// Also here's the list of potential LogTypes:
--// Chats in the first entry of this table corresponds to server.Logs.Chats, it's log type is "Chat"
local indToName = {
	Chats = "Chat";
	Joins = "Join";
	Script = "Script";
	Replications = "Replication";
	NetworkOwners = "NetworkOwner";
	RemoteFires = "RemoteFire";
	Commands = "Command";
	Exploit = "Exploit";
	Errors = "Error";
}
```