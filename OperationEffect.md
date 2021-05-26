# OperationEffect

Operation-based effect

``` swift
public class OperationEffect: Node 
```

## Inheritance

`Node`

## Initializers

### `init(_:channelCount:operations:)`

Initialize the generator for stereo (2 channels)

``` swift
public convenience init(_ input: Node,
                            channelCount: Int,
                            operations: (StereoOperation, [Operation]) -> [Operation]) 
```

#### Parameters

  - input: Node to use for processing
  - channelCount: Only 2 channels are supported, but need to differentiate the initializer
  - operations: Array of operations \[left, right\]

### `init(_:operation:)`

Initialize the generator for stereo (2 channels)

``` swift
public convenience init(_ input: Node,
                            operation: (StereoOperation, [Operation]) -> ComputedParameter) 
```

#### Parameters

  - input: Node to use for processing
  - operation: Operation to generate, can be mono or stereo

### `init(_:operation:)`

Initialize with a stereo operation

``` swift
public convenience init(_ input: Node, operation: (StereoOperation) -> ComputedParameter) 
```

#### Parameters

  - input: Node to use for processing
  - operation: Stereo operation

### `init(_:sporth:)`

Initialize the effect with an input and a valid Sporth string

``` swift
public init(_ input: Node, sporth: String) 
```

#### Parameters

  - input: Node to use for processing
  - sporth: String of valid Sporth code

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode
```

### `parameter1Def`

Specification for Parameter 1

``` swift
public static let parameter1Def 
```

### `parameter2Def`

Specification for Parameter 2

``` swift
public static let parameter2Def 
```

### `parameter3Def`

Specification for Parameter 3

``` swift
public static let parameter3Def 
```

### `parameter4Def`

Specification for Parameter 4

``` swift
public static let parameter4Def 
```

### `parameter5Def`

Specification for Parameter 5

``` swift
public static let parameter5Def 
```

### `parameter6Def`

Specification for Parameter 6

``` swift
public static let parameter6Def 
```

### `parameter7Def`

Specification for Parameter 7

``` swift
public static let parameter7Def 
```

### `parameter8Def`

Specification for Parameter 8

``` swift
public static let parameter8Def 
```

### `parameter9Def`

Specification for Parameter 9

``` swift
public static let parameter9Def 
```

### `parameter10Def`

Specification for Parameter 10

``` swift
public static let parameter10Def 
```

### `parameter11Def`

Specification for Parameter 11

``` swift
public static let parameter11Def 
```

### `parameter12Def`

Specification for Parameter 12

``` swift
public static let parameter12Def 
```

### `parameter13Def`

Specification for Parameter 13

``` swift
public static let parameter13Def 
```

### `parameter14Def`

Specification for Parameter 14

``` swift
public static let parameter14Def 
```

### `parameter1`

Operation parameter 1

``` swift
@Parameter(parameter1Def) public var parameter1: AUValue
```

### `parameter2`

Operation parameter 2

``` swift
@Parameter(parameter2Def) public var parameter2: AUValue
```

### `parameter3`

Operation parameter 3

``` swift
@Parameter(parameter3Def) public var parameter3: AUValue
```

### `parameter4`

Operation parameter 4

``` swift
@Parameter(parameter4Def) public var parameter4: AUValue
```

### `parameter5`

Operation parameter 5

``` swift
@Parameter(parameter5Def) public var parameter5: AUValue
```

### `parameter6`

Operation parameter 6

``` swift
@Parameter(parameter6Def) public var parameter6: AUValue
```

### `parameter7`

Operation parameter 7

``` swift
@Parameter(parameter7Def) public var parameter7: AUValue
```

### `parameter8`

Operation parameter 8

``` swift
@Parameter(parameter8Def) public var parameter8: AUValue
```

### `parameter9`

Operation parameter 9

``` swift
@Parameter(parameter9Def) public var parameter9: AUValue
```

### `parameter10`

Operation parameter 10

``` swift
@Parameter(parameter10Def) public var parameter10: AUValue
```

### `parameter11`

Operation parameter 11

``` swift
@Parameter(parameter11Def) public var parameter11: AUValue
```

### `parameter12`

Operation parameter 12

``` swift
@Parameter(parameter12Def) public var parameter12: AUValue
```

### `parameter13`

Operation parameter 13

``` swift
@Parameter(parameter13Def) public var parameter13: AUValue
```

### `parameter14`

Operation parameter 14

``` swift
@Parameter(parameter14Def) public var parameter14: AUValue
```
