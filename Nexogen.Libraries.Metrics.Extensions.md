## `MetricsExtensions`

```csharp
public static class Nexogen.Libraries.Metrics.Extensions.MetricsExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | SetToCurrentTime(this `IGauge` gauge) |  | 
| `IDisposable` | Timer(this `IGauge` counter) |  | 
| `IDisposable` | Timer(this `IHistogram` histogram) |  | 
| `T` | TrackInProgress(this `IGauge` gauge, `Func<T>` fun) |  | 
| `void` | TrackInProgress(this `IGauge` gauge, `Action` fun) |  | 


