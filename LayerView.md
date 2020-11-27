# LayerView

A layer-backed view with additional APIs for setting background color,
border width, border color, and corner radius. Use if you do not need
to do custom drawing. Supports animations.

``` swift
open class LayerView: NSView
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

### `backgroundColor`

The background color of the view. Corresponds to the
`backgroundColor` property of `CALayer`. Animatable.

``` swift
var backgroundColor = NSColor.clear
```

The default value is no color.

### `borderWidth`

The width of the border around the view. Corresponds to the
`borderWidth` property of `CALayer`.

``` swift
var borderWidth: BorderWidth
```

The default value is 0.

To animate, use `animatableBorderWidthInPoints` or
`animatableBorderWidthInPixels`.

> 

### `animatableBorderWidthInPoints`

An animatable version of the `borderWidth` property. Values
are in points.

``` swift
var animatableBorderWidthInPoints: CGFloat = 0
```

The `fromValue` of the animation will be automatically set
to the current value of `borderWidth`.

> 

### `animatableBorderWidthInPixels`

An animatable version of the `borderWidth` property. Values
are in pixels.

``` swift
var animatableBorderWidthInPixels: CGFloat = 0
```

The `fromValue` of the animation will be automatically set
to the current value of `borderWidth`.

> 

### `borderColor`

The color of the border around the view. Corresponds to the
`borderColor` property of `CALayer`. Animatable.

``` swift
var borderColor = NSColor.black
```

The default value is opaque black.

### `cornerRadius`

The radius of the rounded corners of the view. Corresponds to the
`cornerRadius` property of `CALayer`. Animatable.

``` swift
var cornerRadius: CGFloat = 0
```

The default value is 0.

### `wantsUpdateLayer`

``` swift
var wantsUpdateLayer: Bool
```

## Methods

### `encode(with:)`

``` swift
open override func encode(with aCoder: NSCoder)
```

### `updateLayer()`

``` swift
open override func updateLayer()
```

### `viewDidChangeBackingProperties()`

``` swift
open override func viewDidChangeBackingProperties()
```

### `defaultAnimation(forKey:)`

``` swift
open override class func defaultAnimation(forKey key: NSAnimatablePropertyKey) -> Any?
```

### `animation(forKey:)`

``` swift
open override func animation(forKey key: NSAnimatablePropertyKey) -> Any?
```
