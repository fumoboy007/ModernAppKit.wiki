# ShadowView

A container view that draws a rectangular shadow underneath its content view
in a performant manner.

``` swift
public class ShadowView: NSView
```

## Inheritance

`NSView`

## Initializers

### `init(frame:)`

``` swift
public override init(frame frameRect: NSRect)
```

### `init?(coder:)`

``` swift
public required init?(coder: NSCoder)
```

## Properties

### `shadow`

``` swift
var shadow: NSShadow?
```

### `shadowBlurRadius`

The blur radius (in points) used to render the shadow.

``` swift
var shadowBlurRadius: CGFloat
```

The default value is 3.

### `shadowOffset`

The offset (in points) of the shadow relative to the content view.

``` swift
var shadowOffset
```

The default value is (0, -3).

### `shadowColor`

The color of the shadow.

``` swift
var shadowColor: NSColor
```

The default value is opaque black.

### `contentView`

The view on top of the shadow.

``` swift
var contentView: NSView?
```

The content view must be rectangular and fully opaque in order for the shadow effect
to look convincing.

### `alignmentRectInsets`

``` swift
var alignmentRectInsets: NSEdgeInsets
```

## Methods

### `encode(with:)`

``` swift
public override func encode(with aCoder: NSCoder)
```

### `updateConstraints()`

``` swift
public override func updateConstraints()
```
