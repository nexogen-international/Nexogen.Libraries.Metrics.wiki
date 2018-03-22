## `CollectorBuilderException`

This exception is thrown when a `Nexogen.Libraries.Metrics.ICounterBuilder`, `Nexogen.Libraries.Metrics.ILabelledCounterBuilder`, `Nexogen.Libraries.Metrics.IGaugeBuilder`, `Nexogen.Libraries.Metrics.ILabelledGaugeBuilder`, `Nexogen.Libraries.Metrics.IHistogramBuilder` or `Nexogen.Libraries.Metrics.ILabelledGaugeBuilder` encounters an error during initialization.
```csharp
public class Nexogen.Libraries.Metrics.CollectorBuilderException
    : Exception, ISerializable, _Exception

```

## `IBucket`

Represents a bucket in Histograms
```csharp
public interface Nexogen.Libraries.Metrics.IBucket

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Max | Minimal (exclusive) boundary value of the bucket | 
| `Double` | Min | Maximal (inclusive) boundary value of the bucket | 


## `ICounter`

Counter is a monotonically increasing counter.
```csharp
public interface Nexogen.Libraries.Metrics.ICounter

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Value | The value of the counter is accessable through this property | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Increment() | Increments the counter's value by one. Thread safe. | 
| `void` | Increment(`Double` amount) | Increments the counter's value by one. Thread safe. | 


## `ICounterBuilder`

Common interface for building counter.
```csharp
public interface Nexogen.Libraries.Metrics.ICounterBuilder

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICounterBuilder` | Help(`String` help) | Sets the help text for the counter | 
| `ILabelledCounterBuilder` | LabelNames(`String[]` labelNames) | Sets the label names of the counter. Labels are optional and setting  them causes the builder to build a labelled counter, which requires setting  the label values before use. Labelled collectors are more expensive, but also  more versatile. | 
| `ICounterBuilder` | Name(`String` name) | Set the name of the counter, must follow the guidelines of the backend. | 
| `ICounter` | Register() | Builds and registers the counter to the default registry. | 


## `IGauge`

Gauge represents a value that can go up and down.
```csharp
public interface Nexogen.Libraries.Metrics.IGauge

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Value | The value of the counter can be get or set here.  Accessing the value causes a memory barrier. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Decrement() | Decrement by one. Thread safe. | 
| `void` | Decrement(`Double` amount) | Decrement by one. Thread safe. | 
| `void` | Increment() | Increment by one. Thread safe. | 
| `void` | Increment(`Double` amount) | Increment by one. Thread safe. | 


## `IGaugeBuilder`

Common interface for building gauge.
```csharp
public interface Nexogen.Libraries.Metrics.IGaugeBuilder

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IGaugeBuilder` | Help(`String` help) | Sets the help text for the gauge | 
| `ILabelledGaugeBuilder` | LabelNames(`String[]` labelNames) | Sets the label names of the gauge. Labels are optional and setting  them causes the builder to build a labelled gauge, which requires setting  the label values before use. Labelled collectors are more expensive, but also  more versatile. | 
| `IGaugeBuilder` | Name(`String` name) | Set the name of the gauge, must follow the guidelines of the backend. | 
| `IGauge` | Register() | Builds and registers the gauge to the default registry. | 


## `IHistogram`

Statistical information to show the frequency of data items in successive numerical intervals
```csharp
public interface Nexogen.Libraries.Metrics.IHistogram

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Observe(`Double` value) | Increases number of total items in histogram buckets, based on the specified value | 


## `IHistogramBuilder`

Common interface for building histogram.
```csharp
public interface Nexogen.Libraries.Metrics.IHistogramBuilder

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IHistogramBuilder` | Buckets(`IBucket[]` buckets) | Sets the buckets for the histogram | 
| `IHistogramBuilder` | Help(`String` help) | Sets the help text for the histogram | 
| `ILabelledHistogramBuilder` | LabelNames(`String[]` labelNames) | Sets the label names of the histogram. Labels are optional and setting  them causes the builder to build a labelled histogram, which requires setting  the label values before use. Labelled collectors are more expensive, but also  more versatile. | 
| `IHistogramBuilder` | Name(`String` name) | Set the name of the histogram, must follow the guidelines of the backend. | 
| `IHistogram` | Register() | Builds and registers the histogram to the default registry. | 


## `ILabelledCounter`

A counter with labels. Labels can be used to differentiate  the characteristics of the measer unit. A labelled counter has  a set of label names defined during build and the label values are  given when using the counter. Every unique combination of key-value  label pairs represents a new time series, which can dramatically  increase the amount of data stored.    Returns a counter  after giving the value of labels. The label's count must  be the same as the label names give during build.
```csharp
public interface Nexogen.Libraries.Metrics.ILabelledCounter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICounter` | Labels(`String[]` labels) | Assign value to the configured labels.  The count of values should be the same as the count of labels.  A new counter is created for each tuple of lable values. | 


## `ILabelledCounterBuilder`

Common interface for building labelled counters.
```csharp
public interface Nexogen.Libraries.Metrics.ILabelledCounterBuilder

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ILabelledCounterBuilder` | Help(`String` help) | Sets the help text for the counter | 
| `ILabelledCounterBuilder` | LabelNames(`String[]` labelNames) | Sets the label names of the counter. Labels are optional and setting  them causes the builder to build a labelled counter, which requires setting  the label values before use. Labelled counters are more expensive, but also  more versatile. | 
| `ILabelledCounterBuilder` | Name(`String` name) | Set the name of the counter, must follow the guidelines of the backend. | 
| `ILabelledCounter` | Register() | Builds and registers the counter to the default registry. | 


## `ILabelledGauge`

A gauge with labels. Labels can be used to differentiate  the characteristics of the measer unit. A labelled gauge has  a set of label names defined during build and the label values are  given when using the gauge. Every unique combination of key-value  label pairs represents a new time series, which can dramatically  increase the amount of data stored.    Returns a gauge  after giving the value of labels. The label's count must  be the same as the label names give during build.
```csharp
public interface Nexogen.Libraries.Metrics.ILabelledGauge

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IGauge` | Labels(`String[]` labels) | Assign value to the configured labels.  The count of values should be the same as the count of labels.  A new gauge is created for each tuple of lable values. | 


## `ILabelledGaugeBuilder`

Common interface for building labelled gauges.
```csharp
public interface Nexogen.Libraries.Metrics.ILabelledGaugeBuilder

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ILabelledGaugeBuilder` | Help(`String` help) | Sets the help text for the gauge | 
| `ILabelledGaugeBuilder` | LabelNames(`String[]` labelNames) | Sets the label names of the gauge. Labels are optional and setting  them causes the builder to build a labelled gauge, which requires setting  the label values before use. Labelled gauges are more expensive, but also  more versatile. | 
| `ILabelledGaugeBuilder` | Name(`String` name) | Set the name of the gauge, must follow the guidelines of the backend. | 
| `ILabelledGauge` | Register() | Builds and registers the gauge to the default registry. | 


## `ILabelledHistogram`

A histogram with labels. Labels can be used to differentiate  the characteristics of the measer unit. A labelled histogram has  a set of label names defined during build and the label values are  given when using the histogram. Every unique combination of key-value  label pairs represents a new time series, which can dramatically  increase the amount of data stored.    Returns a histogram  after giving the value of labels. The label's count must  be the same as the label names give during build.
```csharp
public interface Nexogen.Libraries.Metrics.ILabelledHistogram

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IHistogram` | Labels(`String[]` labels) | Assign value to the configured labels.  The count of values should be the same as the count of labels.  A new histogram is created for each tuple of lable values. | 


## `ILabelledHistogramBuilder`

Common interface for building labelled histograms.
```csharp
public interface Nexogen.Libraries.Metrics.ILabelledHistogramBuilder

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ILabelledHistogramBuilder` | Buckets(`IBucket[]` buckets) | Sets the buckets for the histogram | 
| `ILabelledHistogramBuilder` | Help(`String` help) | Sets the help text for the histogram | 
| `ILabelledHistogramBuilder` | LabelNames(`String[]` labelNames) | Sets the label names of the histogram. Labels are optional and setting  them causes the builder to build a labelled histogram, which requires setting  the label values before use. Labelled histograms are more expensive, but also  more versatile. | 
| `ILabelledHistogramBuilder` | Name(`String` name) | Set the name of the histogram, must follow the guidelines of the backend. | 
| `ILabelledHistogram` | Register() | Builds and registers the histogram to the default registry. | 


## `IMetrics`

Contains the builders for the available metric types and the default registry.
```csharp
public interface Nexogen.Libraries.Metrics.IMetrics

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICounterBuilder` | Counter() | Returns a builder for creating a Counter | 
| `IGaugeBuilder` | Gauge() | Returns a builder for creating a Gauge | 
| `IHistogramBuilder` | Histogram() | Returns a builder for creating a Histogram | 


