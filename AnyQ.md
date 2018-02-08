## `JobQueueListener`

Represents a process for handling incoming `[AnyQ.Jobs.JobRequest](AnyQ.Jobs#JobRequest)` objects and directing them to the appropriate `[AnyQ.Jobs.JobHandler](AnyQ.Jobs#JobHandler)`
```csharp
public class AnyQ.JobQueueListener
    : IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Listening | Indicates that the listener is listening for jobs | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<ProcessingCompletedEventArgs>` | ProcessingCompleted | Fired when a `[AnyQ.Jobs.ProcessingRequest](AnyQ.Jobs#ProcessingRequest)` is processed successfully | 
| `EventHandler<ProcessingFailedEventArgs>` | ProcessingFailed | Fired when the processing of a `[AnyQ.Jobs.ProcessingRequest](AnyQ.Jobs#ProcessingRequest)` fails | 
| `EventHandler<ProcessingFailedEventArgs>` | ProcessingTimedOut | Fired when a `[AnyQ.Jobs.JobHandler.ProcessAsync(AnyQ.Jobs.ProcessingRequest,System.Threading.CancellationToken)](AnyQ.Jobs.JobHandler.ProcessAsync(AnyQ.Jobs.ProcessingRequest,System.Threading#CancellationToken))` call times out  (see `[AnyQ.ListenerConfiguration.JobTimeout](AnyQ.ListenerConfiguration#JobTimeout)`) | 
| `EventHandler<RequestRedirectedEventArgs>` | RequestRedirected | Fired when a `[AnyQ.Jobs.ProcessingRequest](AnyQ.Jobs#ProcessingRequest)` is redirected to another queue | 
| `EventHandler<StatusReportedEventArgs>` | StatusReported | Fired when a `[AnyQ.Jobs.JobStatus](AnyQ.Jobs#JobStatus)` report is generated | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddHandler(`JobHandler` handler) | Add a new `[AnyQ.Jobs.JobHandler](AnyQ.Jobs#JobHandler)` for processing of new jobs | 
| `void` | AddHandlerLocator(`IJobHandlerLocator` locator) | Add an `[AnyQ.Jobs.IJobHandlerLocator](AnyQ.Jobs#IJobHandlerLocator)` for loading handlers | 
| `void` | AddRedirectStrategy(`String` queueId, `RedirectStrategy` strategy) | Add or replace a `[AnyQ.Jobs.RedirectStrategy](AnyQ.Jobs#RedirectStrategy)` on a specific `[AnyQ.Queues.IMessageQueue](AnyQ.Queues#IMessageQueue)` | 
| `void` | AddStatusProvider(`IStatusProvider` provider) | Add a new `[AnyQ.Queues.Status.IStatusProvider](AnyQ.Queues.Status#IStatusProvider)` to writing job status | 
| `void` | DeleteMessage(`String` queueId, `String` messageId) | Delete a specific message from the specified queue | 
| `void` | Dispose() | Releases all resources used by the `[AnyQ.JobQueueListener](AnyQ#JobQueueListener)` | 
| `void` | ExecuteJob(`String` queueId, `String` messageId) | Execute a specific job on a queue | 
| `void` | ExecuteJob(`String` queueId) | Execute a specific job on a queue | 
| `Task` | ExecuteJobAsync(`String` queueId, `String` messageId) | Synchronously execute a job from the specified queue | 
| `IMessage` | GetMessage(`String` queueId, `String` messageId) | Get a specific message from the specified queue without removing it from the queue | 
| `IEnumerable<IMessage>` | GetMessages(`String` queueId) | Get a specific message from the specified queue without removing them from the queue | 
| `void` | Listen() | Initiate queue listening on all `[AnyQ.Queues.JobQueue](AnyQ.Queues#JobQueue)`s | 
| `void` | PurgeQueue(`String` queueId) | Delete all messages from the specified queue | 
| `void` | ReceiveMessage(`String` queueId, `String` messageId) | Get a specific message from the specified queue without removing them from the queue | 
| `void` | ReceiveMessage(`String` queueId) | Get a specific message from the specified queue without removing them from the queue | 
| `IMessage` | SendJob(`String` queueId, `String` type, `Object` payload, `String` label) | Send a new job to the specified queue | 
| `void` | Stop(`Boolean` cancelProcessing = False) | Halt queue listening on all `[AnyQ.Queues.JobQueue](AnyQ.Queues#JobQueue)`s | 


## `ListenerConfiguration`

Provides access to common configuration values related to a `[AnyQ.JobQueueListener](AnyQ#JobQueueListener)`
```csharp
public class AnyQ.ListenerConfiguration

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | JobTimeout | Amount of time in milliseconds before a job is canceled and the status is reported as "TimedOut" | 


## `MessageNotFoundException`

Represents an exception indicating that a message cannot be found.
```csharp
public class AnyQ.MessageNotFoundException
    : Exception, ISerializable, _Exception

```

## `QueueNotAvailableException`

Represents an exception indicating that a queue cannot be accessed.
```csharp
public class AnyQ.QueueNotAvailableException
    : Exception, ISerializable, _Exception

```

## `RequestRedirectedEventArgs`

Represents even data associated with a `[AnyQ.Jobs.ProcessingRequest](AnyQ.Jobs#ProcessingRequest)` being redirected
```csharp
public class AnyQ.RequestRedirectedEventArgs
    : EventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FromQueue | Message generated upon redirect | 
| `IMessage` | NewMessage | Message generated upon redirect | 
| `String` | ToQueue | Message generated upon redirect | 


## `ServiceNotAvailableException`

Exception indicating that a queuing service is not available
```csharp
public class AnyQ.ServiceNotAvailableException
    : Exception, ISerializable, _Exception

```

## `StatusReportedEventArgs`

Represents the data related to the recording of a `[AnyQ.Jobs.JobStatus](AnyQ.Jobs#JobStatus)`
```csharp
public class AnyQ.StatusReportedEventArgs
    : EventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `JobStatus` | Status | `[AnyQ.Jobs.JobStatus](AnyQ.Jobs#JobStatus)` being recorded | 