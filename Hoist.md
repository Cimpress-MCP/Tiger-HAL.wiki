Related to the self-embedding nature of arrays is the `Hoist` operation.

Please refer to this sample document for examples for the remainder of the documentation:

```csharp
/// <summary>Defines HAL+JSON transformations for the application.</summary>
sealed class HalProfile
    : IHalProfile
{
    static readonly Uri _pool = new Uri("https://relations.fen.cimpress.io/pool", Absolute);
    static readonly Uri _events = new Uri("https://relations.fen.cimpress.io/events", Absolute);
    static readonly Uri _orderedItem = new Uri("https://relations.fen.cimpress.io/ordered-item", Absolute);
    static readonly Uri _asset = new Uri("https://relations.fen.cimpress.io/asset", Absolute);

    /// <inheritdoc/>
    void IHalProfile.OnTransformationMapCreating(ITransformationMap transformationMap)
    {
        transformationMap
            .Self<PrintJob>(pj => Route("GetByPrintJobId", new { pj.Id }))
            .LinkAndIgnore(_pool, pj => pj.Pool)
            .Link(_events, pj => Route("GetEventsForPrintJob", new { pj.Id }))
            .Embed(_orderedItem, pj => pj.Items, pj => Route("GetPrintJobItem", new { pj.Id }))
            .Link(_asset, pj => pj.Assets, a => new Constant(a.Uri) { Title = a.Role })
            .Ignore(pj => pj.Id, pj => pj.Watchers, pj => pj.Events, pj => pj.Assets);

        transformationMap
            .Self<PrintJobEventCollection, PrintJobEvent>(pjec => Route("GetEventsForPrintJob", new { id = pjec.PrintJobId }))
            .LinkElements("item", pje => Route("GetEvent", new { e.Id, e.PrintJobId }))
            .Link("up", pjec => Route("GetByPrintJobId", new { id = pjec.PrintJobId }))
            .Hoist(pjec => pjec.Count);

        transformationMap
            .Self<PrintJobEvent>(pje => Route("GetEvent", new { pje.Id, pje.PrintJobId }))
            .Link("collection", pje => Route("GetEventsForPrintJob", new { id = pje.PrintJobId }))
            .Link("up", e => Route("GetByPrintJobId", new { id = e.PrintJobId }))
            .Ignore(pj => pj.Id, pj => pj.PrintJobId);

        transformationMap
            .Self<ItemCollection, Item>(ic => Route("GetItemsForPrintJob", new { id = ic.PrintJobId }))
            .LinkElements("item", i => i.ItemUri)
            .Link("up", ic => Route("GetByPrintJobId", new { id = ic.PrintJobId }))
            .Hoist(ic => ic.Count);

        transformationMap
            .Self<Item>(i => i.ItemUri)
            .Link(_asset, i => i.Assets, a => new Constant(a.Uri) { Title = a.Role })
            .Link("collection", i => Route("GetItemsForPrintJob", new { id = i.PrintJobId }))
            .Link("up", i => Route("GetByPrintJobId", new { id = i.PrintJobId }))
            .Ignore(pj => pj.ItemUri, pj => pj.PrintJobId, pj => pj.Assets);
    }
}
```

Calculated properties of values that serialize to arrays can be attached to the parent object (the object with "\_links" and "\_embedded" keys). This is most commonly used for a "count" key, the value of which is the number of members of the array. This is exactly what line 25 of the example does.

```csharp
.Hoist(pjec => pjec.Count);
```

Further properties can relieve client burden when applied usefully. For example, a list of orders could hoist two keys: "count" and "shippedCount", representing the number of orders and the number of orders with status "shipped", respectively. For a client to determine whether all applicable orders have shipped, they can compare these two values for equality without having to retrieve the array, deserialize it, and loop over its elements.

The `Hoist` operation is only meaningful on collection types – types that serialize to arrays in JSON. Types that serialize to objects already have their keys at the top level of themselves.
