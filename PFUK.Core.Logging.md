## `LogDetail`

Holds ambient properties that can be attached to log events.
```csharp
public class PFUK.Core.Logging.LogDetail

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<String, Object>` | AdditionalInfo | The `System.Collections.Generic.Dictionary`2` of Additional Information. | 
| `String` | CorrelationId | The Correlation Id. | 
| `Int32` | CustomerId | The Customer Id. | 
| `String` | CustomerName | The Customer Name. | 
| `Exception` | Exception | The Exception. | 
| `String` | Hostname | The Hostname. | 
| `String` | Layer | The Layer. | 
| `String` | Location | The Location. | 
| `String` | Message | The Message to log. | 
| `String` | Product | The Product. | 
| `DateTime` | Timestamp | The `System.DateTime` Timestamp of the log entry. | 
| `Nullable<Double>` | TotalMilliseconds | The total time in Milliseconds the operation took. | 
| `String` | UserId | The User Id. | 
| `String` | UserName | The Username. | 


## `Logger`

Represents a type used to perform logging.
```csharp
public static class PFUK.Core.Logging.Logger

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | WriteDiagnostic(`LogDetail` logDetail) | Formats and writes an diagnostic log message. | 
| `void` | WriteError(`LogDetail` logDetail) | Formats and writes an error log message. | 
| `void` | WritePerf(`LogDetail` logDetail) | Formats and writes a performance log message. | 
| `void` | WriteUsage(`LogDetail` logDetail) | Formats and writes a usage log message. | 


## `PerfTracker`

Performance logger.
```csharp
public class PFUK.Core.Logging.PerfTracker

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Stop() | Stop the operation and write the performance log. | 


