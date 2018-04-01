## Welcome to the SyncedData-FIVEM wiki!

### [Server Side](https://github.com/AppiChudilko/SyncedData-FIVEM/wiki/Server-Side)
### [Client Side](https://github.com/AppiChudilko/SyncedData-FIVEM/wiki/Client-Side)


***

### Addition

**Player 1**
```csharp
Client.Sync.Data.Set(1, "name", "Test Name");
Client.Sync.Data.Set(1, "isActive", true);
Client.Sync.Data.Set(1, "count", 100000);
```

**Player 2**
```csharp
var name = await Client.Sync.Data.Get(1, "name"); //Result: Test Name
var isActive = await Client.Sync.Data.Get(1, "isActive"); //Result: true
var count = await Client.Sync.Data.Get(1, "count"); //Result: 100000
```

**Server**
```csharp
var name = Server.Sync.Data.Get(1, "name"); //Result: Test Name
var isActive = Server.Sync.Data.Get(1, "isActive"); //Result: true
var count = Server.Sync.Data.Get(1, "count"); //Result: 100000
```
