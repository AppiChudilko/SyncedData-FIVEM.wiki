Welcome to the SyncedData-FIVEM wiki!

## Client Side

### Data.Set()

Params
- **int** - id
- **string** - key
- **object** - value

```csharp
Client.Sync.Data.Set(GetPlayerServerId(PlayerId()), "name", "Test Name");
```


***

### Data.Reset()

Params
- **int** - id
- **string** - key

```csharp
Client.Sync.Data.Reset(GetPlayerServerId(PlayerId()), "name");
```
***

### Data.Get()

Params
- **int** - id
- **string** - key
- **int** - waitMs (Optional), how long client wait callback on the server

```csharp
var name = await Client.Sync.Data.Get(GetPlayerServerId(PlayerId()), "name");
```
***

### Data.Has()

Params
- **int** - id
- **string** - key
- **int** - waitMs (Optional), how long client wait callback on the server

```csharp
bool hasName = await Client.Sync.Data.Has(GetPlayerServerId(PlayerId()), "name");
```