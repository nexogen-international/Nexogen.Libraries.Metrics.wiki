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


## `BucketExtensions`

Contains extension methods to simplify Bucket configuration of `Nexogen.Libraries.Metrics.IHistogramBuilder` and `Nexogen.Libraries.Metrics.ILabelledHistogramBuilder` instances.
```csharp
public static class Nexogen.Libraries.Metrics.BucketExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IHistogramBuilder` | Buckets(this `IHistogramBuilder` builder, `Double[]` bounds) | Generates a continous series of buckets with the specified upper-inclusive bounds, with the first having a lower bound of `System.Double.NegativeInfinity` and upper-incluse bound of the first item of ``.  An extra bucket is implicitly generated for values over the specified buckets (<see href="https://prometheus.io/docs/instrumenting/writing_clientlibs/#histogram" />). | 
| `ILabelledHistogramBuilder` | Buckets(this `ILabelledHistogramBuilder` builder, `Double[]` bounds) | Generates a continous series of buckets with the specified upper-inclusive bounds, with the first having a lower bound of `System.Double.NegativeInfinity` and upper-incluse bound of the first item of ``.  An extra bucket is implicitly generated for values over the specified buckets (<see href="https://prometheus.io/docs/instrumenting/writing_clientlibs/#histogram" />). | 
| `IHistogramBuilder` | ExponentialBuckets(this `IHistogramBuilder` builder, `Double` start, `Double` factor, `Int32` count) | Generates `` count buckets, the first having the upper-incluse bound of start, others having an upper-inclusive bound that is the multiple of the previous bucket's upper-incluseive bound by ``.  An extra bucket is implicitly generated for values over the specified buckets (<see href="https://prometheus.io/docs/instrumenting/writing_clientlibs/#histogram" />).    The generated buckets are registered to ``. | 
| `ILabelledHistogramBuilder` | ExponentialBuckets(this `ILabelledHistogramBuilder` builder, `Double` start, `Double` factor, `Int32` count) | Generates `` count buckets, the first having the upper-incluse bound of start, others having an upper-inclusive bound that is the multiple of the previous bucket's upper-incluseive bound by ``.  An extra bucket is implicitly generated for values over the specified buckets (<see href="https://prometheus.io/docs/instrumenting/writing_clientlibs/#histogram" />).    The generated buckets are registered to ``. | 
| `IHistogramBuilder` | LinearBuckets(this `IHistogramBuilder` builder, `Double` min, `Double` width, `Int32` count) | Generates `` count buckets of equal ``, with the first having a lower bound of `System.Double.NegativeInfinity` and upper-incluse bound of ``.  An extra bucket is implicitly generated for values over the specified buckets (<see href="https://prometheus.io/docs/instrumenting/writing_clientlibs/#histogram" />).    The generated buckets are registered to ``. | 
| `ILabelledHistogramBuilder` | LinearBuckets(this `ILabelledHistogramBuilder` builder, `Double` min, `Double` width, `Int32` count) | Generates `` count buckets of equal ``, with the first having a lower bound of `System.Double.NegativeInfinity` and upper-incluse bound of ``.  An extra bucket is implicitly generated for values over the specified buckets (<see href="https://prometheus.io/docs/instrumenting/writing_clientlibs/#histogram" />).    The generated buckets are registered to ``. | 


