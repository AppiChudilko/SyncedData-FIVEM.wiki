### Data.Set()

Params
- **int** - id
- **string** - key
- **object** - value

```csharp
Server.Sync.Data.Set(1, "name", "Test Name");
```


***

### Data.Reset()

Params
- **int** - id
- **string** - key

```csharp
Server.Sync.Data.Reset(1, "name");
```
***

### Data.Get()

Params
- **int** - id
- **string** - key

```csharp
var name = Server.Sync.Data.Get(1, "name");
```
***

### Data.Has()

Params
- **int** - id
- **string** - key

```csharp
bool hasName = Server.Sync.Data.Has(1, "name");
```