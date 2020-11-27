# EagerLayoutManager

An `NSLayoutManager` subclass that performs layout immediately whenever text changes
or whenever the geometry of a text container changes.

``` swift
open class EagerLayoutManager: NSLayoutManager, EagerLayoutManaging
```

> 

## Inheritance

`EagerLayoutManaging`, `NSLayoutManager`

## Initializers

### `init()`

``` swift
public override init()
```

### `init?(coder:)`

``` swift
public required init?(coder: NSCoder)
```

## Properties

### `didCompleteLayoutNotification`

``` swift
let didCompleteLayoutNotification
```

### `textStorage`

``` swift
var textStorage: NSTextStorage?
```

## Methods

### `textContainerChangedGeometry(_:)`

``` swift
open override func textContainerChangedGeometry(_ container: NSTextContainer)
```

### `performFullLayout()`

``` swift
open func performFullLayout()
```
