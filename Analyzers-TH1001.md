# TH1001: Ignoring is meaningless because selector is not a simple property selector.

| Property                    | Value    |
| --------------------------- | -------- |
| Id                          | TH1001  |
| Category                    | Usage    |
| Default Severity            | Warn     |
| Enabled by Default          | &#x2713; |
| Supports Fade\-Out          | \-       |
| Supports Fade\-Out Analyzer | \-       |

## Code with Diagnostic

```csharp
transformationMap.LinkAndIgnore("relation", l => Method(l.Link));
```

## Code with Fix

```csharp
transformationMap.Link("relation", l => Method(l.Link));
```

## Explanation

The method `LinkAndIgnore` uses its second argument equivalently to the argument to `Ignore`. Ignoring anything but a simple property selector has no effect, and it incurs a slight runtime cost.
