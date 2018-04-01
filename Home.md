## Welcome to the SyncedData-FIVEM wiki!

### [Server Side](https://github.com/AppiChudilko/SyncedData-FIVEM/wiki/Server-Side)
### [Client Side](https://github.com/AppiChudilko/SyncedData-FIVEM/wiki/Client-Side)


***

### Addition

**Player 1**
```csharp
Client.Sync.Data.Set(1, "name", "Test Name");
```

**Player 2**
```csharp
var name = await Client.Sync.Data.Get(1, "name"); //Result: Test Name
```
