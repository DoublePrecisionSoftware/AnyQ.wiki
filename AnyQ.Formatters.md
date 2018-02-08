## `IPayloadFormatter`

Provides methods for reading and writing payload data to and from the serialized `System.String`
```csharp
public interface AnyQ.Formatters.IPayloadFormatter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Read(`String` payloadString) |  | 
| `String` | Write(`Object` payload) | Write the data to a `System.String` | 