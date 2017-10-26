[`leaflet-draw-toolbar`]: https://github.com/justinmanley/leaflet-draw-toolbar

Leaflet.toolbar is designed to be easily extended.

Library and plugin designers may want to provide application developers with simple toolbars exposing their plugins to users. Leaflet.toolbar makes this as easy as subclassing `LeafletToolbar.Control` or `LeafletToolbar.Popup`.

Note that toolbar actions should subclass `LeafletToolbar.ToolbarAction`, which provides defaults for the action's sub-toolbar and toolbar icon and includes private methods for constructing the toolbar icon.

When application developers using [`leaflet-draw-toolbar`] instantiate a toolbar to expose drawing functionality to users, they need only write
```javascript
new LeafletToolbar.DrawToolbar().addTo(map);
```

If application developers wish to change the actions exposed to the user, they may do so easily when the toolbar is instantiated.

```javascript
new LeafletToolbar.DrawToolbar({ actions: [LeafletToolbar.DrawAction.Marker]} ).addTo(map); // only allow users to create markers.
```

### Examples

See [`leaflet-draw-toolbar`] and [`Leaflet.DistortableImage`](https://github.com/publiclab/Leaflet.DistortableImage), as well as the [`examples`](https://github.com/Leaflet/Leaflet.toolbar/tree/master/examples) directory of `Leaflet.Toolbar`.

### LeafletToolbar.Toolbar

Library developers wishing to create toolbar interfaces that are drastically different from either a popup-style or a control-style toolbar may subclass the abstract class `LeafletToolbar.Toolbar`.  Any toolbar class extending `LeafletToolbar.Toolbar` must implement `#onAdd` and `#onRemove`.  The `#onAdd` method should call `LeafletToolbar.Toolbar#appendToContainer` with a DOM Node to contain the toolbar.

