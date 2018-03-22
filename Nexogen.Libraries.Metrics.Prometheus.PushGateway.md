## `PushGateway`

Pushgateway exporter for Prometheus.
```csharp
public class Nexogen.Libraries.Metrics.Prometheus.PushGateway.PushGateway
    : IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Dispose the pushgateway with its client. | 
| `void` | Push(`IExposable` metrics, `String` job) | Pushes a metric to the push gateway. | 
| `Task` | PushAsync(`IExposable` metrics, `String` job) | Pushes a metric to the push gateway asynchronously . | 


