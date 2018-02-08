## `IStatusProvider`

Provides methods for writing [AnyQ.Jobs.JobStatus](AnyQ.Jobs#jobstatus) entries to a store
```csharp
public interface AnyQ.Queues.Status.IStatusProvider

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | WriteStatus(`JobStatus` status) | Write the provided status to the store | 