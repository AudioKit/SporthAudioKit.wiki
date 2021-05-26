# StereoOperation

Stereo version of ComputedParameter

``` swift
open class StereoOperation: ComputedParameter 
```

## Inheritance

[`ComputedParameter`](./ComputedParameter)

## Initializers

### `init(_:)`

Initialize the stereo operation with a Sporth string

``` swift
public init(_ operationString: String) 
```

#### Parameters

  - operationString: Valid Sporth string (proceed with caution

### `init(module:setup:inputs:)`

Initialize the stereo operation

``` swift
public init(module: String, setup: String = "", inputs: OperationParameter...) 
```

#### Parameters

  - module: Sporth unit generator
  - setup: Any setup Sporth code that this operation may require
  - inputs: All the parameters of the operation

## Properties

### `description`

Redefining description to return the operation string

``` swift
open var description: String 
```

### `input`

Default stereo input to any operation stack

``` swift
public static var input 
```

## Methods

### `toMono()`

Create a mono signal by dropping the right channel

``` swift
public func toMono() -> Operation 
```

### `left()`

Create a mono signal by dropping the right channel

``` swift
public func left() -> Operation 
```

### `right()`

Create a mono signal by dropping the left channel

``` swift
public func right() -> Operation 
```

### `toStereo()`

An operation is requiring a parameter to be stereo, which in this case, it is, so just return self

``` swift
public func toStereo() -> StereoOperation 
```

## Operators

### `+`

Helper function for addition

``` swift
public static func + (first: StereoOperation, second: StereoOperation) -> StereoOperation 
```

#### Parameters

  - first: 1st parameter
  - second: 2nd parameter
