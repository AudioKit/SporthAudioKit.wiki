# Numeric

Very simple protocol for anything with an intrinsic floating point value.
Allows constants to be passed into an AudioKit operation as well as other operations.

``` swift
public protocol Numeric: OperationParameter 
```

## Inheritance

[`OperationParameter`](./OperationParameter)

## Requirements

### value()

Raw value of the numeric parameter

``` swift
func value() -> Double
```
