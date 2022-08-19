# OperationParameter

OperationParameters are simply arguments that can be passed into ComputedParameters
These could be numbers (floats, doubles, ints) or other operations themselves
Since parameters can be audio in mono or stereo format, the protocol
requires that an OperationParameter defines method to switch between stereo and mono

``` swift
public protocol OperationParameter: CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`

## Default Implementations

### `toMono()`

Most parameters are mono, so the default is just to return the parameter wrapped in a mono operation

``` swift
public func toMono() -> Operation 
```

### `toStereo()`

Most parameters are mono, so the default is to duplicate the parameter in both stereo channels

``` swift
public func toStereo() -> StereoOperation 
```

## Requirements

### toMono()

Require a function to produce a mono operation regarcless of the mono/stereo nature of the parameter

``` swift
func toMono() -> Operation
```

### toStereo()

Require a function to produce a stereo operation regardless of the mono/stereo nature of the parameter

``` swift
func toStereo() -> StereoOperation
```
