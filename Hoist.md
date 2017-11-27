Related to the self-embedding nature of arrays is the `Hoist` operation.

Please refer to this sample document for examples for the remainder of the documentation:

```csharp
/// <summary>Defines HAL+JSON transformations for the application.</summary>
sealed class HalProfile
    : IHalProfile
{
    static readonly Uri _pool = new Uri("https://relations.fen.cimpress.io/pool", Absolute);
    static readonly Uri _events = new Uri("https://relations.fen.cimpress.io/events", Absolute);
    static readonly Uri _items = new Uri("https://relations.fen.cimpress.io/items", Absolute);
    static readonly Uri _assets = new Uri("https://relations.fen.cimpress.io/assets", Absolute);

    /// <inheritdoc/>
    void IHalProfile.OnTransformationMapCreating(ITransformationMap transformationMap)
    {
        transformationMap
            .Self<PrintJob>(pj => Route("GetByPrintJobId", new { pj.Id }))
            .Link(_pool, pj => Const(pj.Pool))
            .Link(_events, pj => Route("GetEventsForPrintJob", new { pj.Id }))
            .Embed(_items, pj => pj.Items, pj => Route("GetItemsForPrintJob", new { pj.Id }))
            .Link(_assets, pj => pj.Assets, a => new Constant(a.Uri) { Title = a.Role })
            .Ignore(pj => pj.Id, pj => pj.Pool, pj => pj.Watchers, pj => pj.Events, pj => pj.Assets);

        transformationMap
            .Self<PrintJobEventCollection>(pjec => Route("GetEventsForPrintJob", new { id = pjec.PrintJobId }))
            .Link("up", pjec => Route("GetByPrintJobId", new { id = pjec.PrintJobId }))
            .Hoist(pjec => pjec.Count);

        transformationMap
            .Self<PrintJobEvent>(e => Route("GetEvent", new { e.Id, e.PrintJobId }))
            .Link("index", e => Route("GetEventsForPrintJob", new { id = e.PrintJobId }))
            .Link("up", e => Route("GetByPrintJobId", new { id = e.PrintJobId }))
            .Ignore(pj => pj.Id, pj => pj.PrintJobId);

        transformationMap
            .Self<ItemCollection>(ic => Route("GetItemsForPrintJob", new { id = ic.PrintJobId }))
            .Link("up", ic => Route("GetByPrintJobId", new { id = ic.PrintJobId }))
            .Hoist(ic => ic.Count);

        transformationMap
            .Self<Item>(i => Const(i.ItemUri))
            .Link(_assets, i => i.Assets, a => new Constant(a.Uri) { Title = a.Role })
            .Link("index", i => Route("GetItemsForPrintJob", new { id = i.PrintJobId }))
            .Link("up", i => Route("GetByPrintJobId", new { id = i.PrintJobId }))
            .Ignore(pj => pj.ItemUri, pj => pj.PrintJobId, pj => pj.Assets);
    }
}
```

Calculated properties of values that serialize to arrays can be attached to the parent object (the object with "\_links" and "\_embedded" keys). This is most commonly used for a "count" key, the value of which is the number of members of the array. This is exactly what line 26 of the example does.

```csharp
.Hoist(pjec => pjec.Count);
```

Further properties can relieve client burden when applied usefully. For example, a list of orders could hoist two keys: "count" and "shippedCount", representing the number of orders and the number of orders with status "shipped", respectively. For a client to determine whether all applicable orders have shipped, they can compare these two values for equality without having to retrieve the array, deserialize it, and loop over its elements.

The `Hoist` operation is only meaningful on types that JSON.NET will resolve to a `JsonArrayContract` – types that serialize to arrays in JSON. Types that serialize to objects already have their keys at the top level of themselves.
