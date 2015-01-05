Leaflet.Toolbar is designed to be easily extended.

Library and plugin designers may want to provide application developers with simple toolbars exposing their plugins to users. Leaflet.Toolbar makes this as easy as subclassing `L.Toolbar.Control` or `L.Toolbar.Popup`.

Note that toolbar actions should subclass `L.ToolbarAction`, which provides defaults for the action's sub-toolbar and toolbar icon and includes private methods for constructing the toolbar icon.

For example, the toolbar for `Leaflet.draw` can be defined as an extension of `L.Toolbar.Control`:
```javascript
L.DrawToolbar = L.Toolbar.Control.extend({
    options: {
        actions: [
            L.Draw.Polygon,
            L.Draw.Polyline,
            L.Draw.Marker,
            L.Draw.Rectangle,
            L.Draw.Circle            
        ],
        className: 'leaflet-draw-toolbar' // Style the toolbar with Leaflet.draw's custom CSS
    }
});
```

When application developers using `Leaflet.draw` create a toolbar to expose drawing functionality to users, they need only write
```javascript
new L.DrawToolbar().addTo(map);
```

If application developers wish to change the actions exposed to the user, they may do so easily when the toolbar is instantiated.

```javascript
new L.DrawToolbar({ actions: [L.Draw.Marker]} ).addTo(map); // only allow users to create markers.
```

### Examples

See [`Leaflet.draw`]() and [`Leaflet.DistortableImage`](https://github.com/publiclab/Leaflet.DistortableImage), as well as the [`examples`](https://github.com/manleyjster/Leaflet.Toolbar/tree/master/examples) directory of `Leaflet.Toolbar`.

### L.Toolbar

Library developers wishing to create toolbar interfaces that are drastically different from either a popup-style or a control-style toolbar may subclass the abstract class `L.Toolbar`.  Any toolbar class extending `L.Toolbar` must implement `#onAdd` and `#onRemove`.  The `#onAdd` method should call `L.Toolbar#appendToContainer` with a DOM Node to contain the toolbar.

