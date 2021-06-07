# Types

  - [SynthKick](./SynthKick):
    Kick Drum Synthesizer Instrument
  - [SynthSnare](./SynthSnare):
    Snare Drum Synthesizer Instrument
  - [Operation](./Operation):
    An Operation is a computed parameter that can be passed to other operations in the same operation node
  - [OperationEffect](./OperationEffect):
    Operation-based effect
  - [OperationGenerator](./OperationGenerator):
    Operation-based generator
  - [StereoOperation](./StereoOperation):
    Stereo version of ComputedParameter

# Protocols

  - [Numeric](./Numeric):
    Very simple protoocol for anything with an instrinsic floating point value.
    Allows constants to be passed into an AudioKit operation as well as other operations.
  - [ComputedParameter](./ComputedParameter):
    A computed parameter differs from a regular parameter in that it only exists within an operation
    (unlike float, doubles, and ints which have a value outside of an operation)
  - [OperationParameter](./OperationParameter):
    OperationParameters are simply arguments that can be passed into ComputedParameters
    These could be numbers (floats, doubles, ints) or other operations themselves
    Since parameters can be audio in mono or stereo format, the protocol
    requires that an OperationParameter defines method to switch between stereo and mono

# Global Functions

  - [abs(\_:​)](./abs\(__\)):
    Performs absolute value on the operation
  - [floor(\_:​)](./floor\(__\)):
    Performs floor calculation on the operation
  - [fract(\_:​)](./fract\(__\)):
    Returns the fractional part of the operation (as opposed to the integer part)
  - [log(\_:​)](./log\(__\)):
    Performs natural logarithm on the operation
  - [log10(\_:​)](./log10\(__\)):
    Performs Base 10 logarithm on the operation
  - [max(*:​*:​)](./max\(____\)):
    Maximum of two operations
  - [max(*:​*:​)](./max\(____\)):
    Maximum of an operation and a parameter
  - [max(*:​*:​)](./max\(____\)):
    Maximum of an operation and a parameter
  - [min(*:​*:​)](./min\(____\)):
    Minimum of two operations
  - [min(*:​*:​)](./min\(____\)):
    Minimum of an operation and a parameter
  - [min(*:​*:​)](./min\(____\)):
    Minimum of an operation and a parameter
  - [round(\_:​)](./round\(__\)):
    Rounds the operation to the nearest integer
  - [mixer(*:​*:​balance:​)](./mixer\(____balance_\)):
    Mix together two parameters

# Extensions

  - [Double](./Double)
