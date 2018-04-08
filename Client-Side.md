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


## Work only client side (It is not sync data)

### Data.SetLocally()

Params
- **int** - id
- **string** - key
- **object** - value

```csharp
Client.Sync.Data.SetLocally(GetPlayerServerId(PlayerId()), "name", "Test Name");
```


***

### Data.ResetLocally()

Params
- **int** - id
- **string** - key

```csharp
Client.Sync.Data.ResetLocally(GetPlayerServerId(PlayerId()), "name");
```
***

### Data.GetLocally()

Params
- **int** - id
- **string** - key
- **int** - waitMs (Optional), how long client wait callback on the server

```csharp
var name = Client.Sync.Data.GetLocally(GetPlayerServerId(PlayerId()), "name");
```
***

### Data.HasLocally()

Params
- **int** - id
- **string** - key
- **int** - waitMs (Optional), how long client wait callback on the server

```csharp
bool hasName = Client.Sync.Data.HasLocally(GetPlayerServerId(PlayerId()), "name");
```