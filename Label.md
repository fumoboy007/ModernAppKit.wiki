# Label

An `AutoLayoutTextView` subclass that acts like a label.

``` swift
public class Label: AutoLayoutTextView
```

Specifically, it is non-editable, does not draw a background by default, allows vibrancy, etc.

## Inheritance

[`AutoLayoutTextView`](./AutoLayoutTextView)

## Initializers

### `init(frame:textContainer:)`

``` swift
public override init(frame frameRect: NSRect, textContainer container: NSTextContainer?)
```

### `init?(coder:)`

``` swift
public required init?(coder: NSCoder)
```

## Properties

### `allowsVibrancy`

``` swift
var allowsVibrancy: Bool
```

### `drawsBackground`

``` swift
var drawsBackground: Bool
```

### `isEditable`

``` swift
var isEditable: Bool
```

### `acceptsFirstResponder`

``` swift
var acceptsFirstResponder: Bool
```

## Methods

### `encode(with:)`

``` swift
public override func encode(with aCoder: NSCoder)
```

### `resignFirstResponder()`

``` swift
public override func resignFirstResponder() -> Bool
```

### `hitTest(_:)`

``` swift
public override func hitTest(_ point: NSPoint) -> NSView?
```
