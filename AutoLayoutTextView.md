# AutoLayoutTextView

An `NSTextView` subclass that implements `intrinsicContentSize` so that the text view
can participate in layout outside of a scroll view.

``` swift
open class AutoLayoutTextView: NSTextView
```

> 

> 

## Inheritance

`NSTextView`

## Initializers

### `init(frame:)`

``` swift
public override convenience init(frame frameRect: NSRect)
```

### `init(frame:textContainer:)`

``` swift
public override init(frame frameRect: NSRect, textContainer container: NSTextContainer?)
```

### `init?(coder:)`

``` swift
public required init?(coder: NSCoder)
```

## Properties

### `stronglyReferencesTextStorage`

``` swift
var stronglyReferencesTextStorage: Bool
```

### `intrinsicContentSize`

``` swift
var intrinsicContentSize: NSSize
```

## Methods

### `encode(with:)`

``` swift
open override func encode(with aCoder: NSCoder)
```

### `didCompleteLayout()`

Called when the layout manager completes layout.

``` swift
open func didCompleteLayout()
```

The default implementation of this method invalidates the intrinsic content size.

### `invalidateIntrinsicContentSize()`

``` swift
open override func invalidateIntrinsicContentSize()
```

### `scaleUnitSquare(to:)`

``` swift
open override func scaleUnitSquare(to newUnitSize: NSSize)
```
