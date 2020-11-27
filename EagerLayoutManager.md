# EagerLayoutManager

An `NSLayoutManager` subclass that performs layout immediately whenever text changes
or whenever the geometry of a text container changes. `EagerLayoutManager` posts a
`.didCompleteLayout` notification when it completes layout. The text storage must be
an instance of `EagerTextStorage`.

``` swift
open class EagerLayoutManager: NSLayoutManager, EagerLayoutManaging
```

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
@objc open func performFullLayout()
```
