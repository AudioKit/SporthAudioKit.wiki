# Operation

An Operation is a computed parameter that can be passed to other operations in the same operation node

``` swift
open class Operation: ComputedParameter 
```

## Inheritance

[`ComputedParameter`](./ComputedParameter)

## Initializers

### `init(_:)`

Initialize the operation as a constant value

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: Constant value as an operation

### `init(_:)`

Initialize the operation with a Sporth string

``` swift
public init(_ operationString: String) 
```

#### Parameters

  - operationString: Valid Sporth string (proceed with caution

### `init(module:setup:inputs:)`

Initialize the operation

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

### `leftInput`

Left input to any stereo operation

``` swift
public static var leftInput 
```

### `rightInput`

Right input to any stereo operation

``` swift
public static var rightInput 
```

### `trigger`

Dummy trigger

``` swift
public static var trigger 
```

### `parameters`

An= array of 14 parameters which may be sent to operations

``` swift
public static var parameters: [Operation] =
        [Operation("(0 p) "),
         Operation("(1 p) "),
         Operation("(2 p) "),
         Operation("(3 p) "),
         Operation("(4 p) "),
         Operation("(5 p) "),
         Operation("(6 p) "),
         Operation("(7 p) "),
         Operation("(8 p) "),
         Operation("(9 p) "),
         Operation("(10 p) "),
         Operation("(11 p) "),
         Operation("(12 p) "),
         Operation("(13 p) ")]
```

## Methods

### `gatedADSREnvelope(gate:attack:decay:sustain:release:)`

Gate based linear AHD envelope generator

``` swift
public func gatedADSREnvelope(
        gate: OperationParameter,
        attack: OperationParameter = 0.1,
        decay: OperationParameter = 0.0,
        sustain: OperationParameter = 1,
        release: OperationParameter = 0.2
        ) -> Operation 
```

#### Parameters

  - gate: 1 for on and 0 for off
  - attack: Attack duration, in seconds. (Default: 0.1)
  - hold: Hold duration, in seconds. (Default: 0.3)
  - release: Release duration, in seconds. (Default: 0.2)

### `brownianNoise(amplitude:)`

Brownian noise generator

``` swift
public static func brownianNoise(amplitude: OperationParameter = 1.0) -> Operation 
```

#### Parameters

  - amplitude: Overall level. (Default: 1.0, Minimum: 0, Maximum: 1.0)

### `pinkNoise(amplitude:)`

Faust-based pink noise generator

``` swift
public static func pinkNoise(amplitude: OperationParameter = 1.0) -> Operation 
```

#### Parameters

  - amplitude: Overall level. (Default: 1.0, Minimum: 0, Maximum: 1.0)

### `whiteNoise(amplitude:)`

White noise generator

``` swift
public static func whiteNoise(amplitude: OperationParameter = 1.0) -> Operation 
```

#### Parameters

  - amplitude: Overall level. (Default: 1.0, Minimum: 0.0, Maximum: 10.0)

### `fmOscillator(baseFrequency:carrierMultiplier:modulatingMultiplier:modulationIndex:amplitude:)`

Classic FM Synthesis audio generation.

``` swift
public static func fmOscillator(baseFrequency: OperationParameter = 440,
                                    carrierMultiplier: OperationParameter = 1.0,
                                    modulatingMultiplier: OperationParameter = 1.0,
                                    modulationIndex: OperationParameter = 1.0,
                                    amplitude: OperationParameter = 0.5) -> Operation 
```

#### Parameters

  - baseFrequency: In cycles per second, or Hz, this is the common denominator for the carrier and modulating frequencies. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - carrierMultiplier: This multiplied by the baseFrequency gives the carrier frequency. (Default: 1.0, Minimum: 0.0, Maximum: 1000.0)
  - modulatingMultiplier: This multiplied by the baseFrequency gives the modulating frequency. (Default: 1.0, Minimum: 0.0, Maximum: 1000.0)
  - modulationIndex: This multiplied by the modulating frequency gives the modulation amplitude. (Default: 1.0, Minimum: 0.0, Maximum: 1000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 10.0)

### `morphingOscillator(frequency:amplitude:index:)`

Morphing Oscillator

``` swift
public static func morphingOscillator(frequency: OperationParameter = 440,
                                          amplitude: OperationParameter = 1,
                                          index: OperationParameter = 0) -> Operation 
```

#### Parameters

  - frequency: Frequency in cycles per second (Default: 440)
  - amplitude: Amplitude of the output (Default: 1)
  - index: Index of waveform 0.0 - 3.0 where 0 = sine, 1 = square, 2 = sawtooth, 3 = reversed sawtooth

### `phasor(frequency:phase:)`

Produces a normalized sawtooth wave between the values of 0 and 1. Phasors
are often used when building table-lookup oscillators.

``` swift
public static func phasor(frequency: OperationParameter = 1, phase: Double = 0) -> Operation 
```

#### Parameters

  - frequency: Frequency in cycles per second, or Hz. (Default: 1.0, Minimum: 0.0, Maximum: 1000.0)
  - phase: Initial phase (Default: 0)

### `sawtooth(frequency:amplitude:phase:)`

Simple sawtooth oscillator, not-band limited, can be used for LFO or wave,
but sawtoothWave is probably better for audio.

``` swift
public static func sawtooth(frequency: OperationParameter = 440,
                                amplitude: OperationParameter = 0.5,
                                phase: OperationParameter = 0) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 1.0)

### `reverseSawtooth(frequency:amplitude:phase:)`

Simple reverse sawtooth oscillator, not-band limited, can be used for LFO or wave.

``` swift
public static func reverseSawtooth(frequency: OperationParameter = 440,
                                       amplitude: OperationParameter = 0.5,
                                       phase: OperationParameter = 0) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 1.0)

### `sawtoothWave(frequency:amplitude:)`

Bandlimited sawtooth oscillator This is a bandlimited sawtooth oscillator
ported from the "sawtooth" function from the Faust programming language.

``` swift
public static func sawtoothWave(frequency: OperationParameter = 440,
                                    amplitude: OperationParameter = 0.5) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 1.0)

### `sineWave(frequency:amplitude:)`

Standard Sine Wave

``` swift
public static func sineWave(frequency: OperationParameter = 440,
                                amplitude: OperationParameter = 1) -> Operation 
```

#### Parameters

  - frequency: Frequency in cycles per second (Default: 440)
  - amplitude: Amplitude of the output (Default: 1)

### `square(frequency:amplitude:phase:)`

Simple square oscillator, not-band limited, can be used for LFO or wave,
but squareWave is probably better for audio.

``` swift
public static func square(frequency: OperationParameter = 440,
                              amplitude: OperationParameter = 0.5,
                              phase: OperationParameter = 0) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 1.0)

### `squareWave(frequency:amplitude:pulseWidth:)`

This is a bandlimited square oscillator ported from the "square" function
from the Faust programming language.

``` swift
public static func squareWave(frequency: OperationParameter = 440,
                                  amplitude: OperationParameter = 1.0,
                                  pulseWidth: OperationParameter = 0.5) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0, Maximum: 20000)
  - amplitude: Output amplitude (Default: 1.0, Minimum: 0, Maximum: 10)
  - pulseWidth: Duty cycle width. (Default: 0.5, Minimum: 0, Maximum: 1)

### `triangle(frequency:amplitude:phase:)`

Simple triangle oscillator, not-band limited, can be used for LFO or wave,
but triangleWave is probably better for audio.

``` swift
public static func triangle(frequency: OperationParameter = 440,
                                amplitude: OperationParameter = 0.5,
                                phase: OperationParameter = 0) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 1.0)

### `triangleWave(frequency:amplitude:)`

This is a bandlimited triangle oscillator
ported from the "triangle" function from the Faust programming language.

``` swift
public static func triangleWave(frequency: OperationParameter = 440,
                                    amplitude: OperationParameter = 0.5) -> Operation 
```

#### Parameters

  - frequency: In cycles per second, or Hz. (Default: 440, Minimum: 0.0, Maximum: 20000.0)
  - amplitude: Output Amplitude. (Default: 0.5, Minimum: 0.0, Maximum: 1.0)

### `pluckedString(trigger:frequency:amplitude:lowestFrequency:)`

Karplus-Strong plucked string instrument.

``` swift
public static func pluckedString(
        trigger: Operation,
        frequency: OperationParameter = 110,
        amplitude: OperationParameter = 0.5,
        lowestFrequency: Double = 110
        ) -> Operation 
```

#### Parameters

  - trigger: Triggering operation
  - frequency: Variable frequency. Values less than the lowest frequency will be doubled until it is greater than that. (Default: 110, Minimum: 0, Maximum: 22000)
  - amplitude: Amplitude (Default: 0.5, Minimum: 0, Maximum: 1)
  - lowestFrequency: Sets the initial frequency. This frequency is used to allocate all the buffers needed for the delay. This should be the lowest frequency you plan on using. (Default: 110)

### `vocalTract(frequency:tonguePosition:tongueDiameter:tenseness:nasality:)`

Karplus-Strong plucked string instrument.

``` swift
public static func vocalTract(
        frequency: OperationParameter = 160.0,
        tonguePosition: OperationParameter = 0.5,
        tongueDiameter: OperationParameter = 1.0,
        tenseness: OperationParameter = 0.6,
        nasality: OperationParameter = 0.0) -> Operation 
```

NOTE:  This node is CPU intensitve and will drop packet if your buffer size is
too short. It requires at least 64 samples on an iPhone X, for example.

#### Parameters

  - frequency: Glottal frequency.
  - tonguePosition: Tongue position (0-1)
  - tongueDiameter: Tongue diameter (0-1)
  - tenseness: Vocal tenseness. 0 = all breath. 1=fully saturated.
  - nasality: Sets the velum size. Larger values of this creates more nasally sounds.

### `count(maximum:looping:)`

Keep track of the number of times a trigger has fired

``` swift
public func count(maximum: OperationParameter = 1_000_000, looping: Bool = true) -> Operation 
```

#### Parameters

  - maximum: Largest value to hold before looping or being pinned to this value
  - looping: If set to true, when the maximum is reaching, the count goes back to zero, otherwise it stays at the maximum

### `dividedBy(_:)`

Division of parameters

``` swift
public func dividedBy(_ denominator: OperationParameter) -> Operation 
```

#### Parameters

  - denominator: The amount to divide

### `increment(on:by:minimum:maximum:)`

Increment a signal by a default value of 1

``` swift
public func increment(on trigger: OperationParameter,
                          by step: OperationParameter = 1.0,
                          minimum: OperationParameter = 0.0,
                          maximum: OperationParameter = 1_000_000) -> Operation 
```

#### Parameters

  - on: When to increment
  - by: Increment amount (Default: 1)
  - minimum: Increment amount (Default: 1)
  - maximum: Increment amount (Default: 1)

### `offsetBy(_:)`

Offsetting by way of addition

``` swift
public func offsetBy(_ parameter: OperationParameter) -> Operation 
```

#### Parameters

  - parameter: The amount to offset by

### `plus(_:)`

Addition/Summation of operations

``` swift
public func plus(_ parameter: OperationParameter) -> Operation 
```

#### Parameters

  - parameter: The amount to add

### `scale(minimum:maximum:)`

This scales from -1 to 1 to a range defined by a minimum and maximum point in the input and output domain.

``` swift
public func scale(minimum: OperationParameter = 0,
                      maximum: OperationParameter = 1) -> Operation 
```

#### Parameters

  - minimum: Minimum value to scale to. (Default: 0)
  - maximum: Maximum value to scale to. (Default: 1)

### `scaledBy(_:)`

Offsetting by way of multiplication

``` swift
public func scaledBy(_ parameter: OperationParameter) -> Operation 
```

#### Parameters

  - parameter: The amount to scale by

### `minus(_:)`

Subtraction of parameters

``` swift
public func minus(_ subtrahend: OperationParameter) -> Operation 
```

#### Parameters

  - subtrahend: The amount to subtract

### `times(_:)`

Multiplication of parameters

``` swift
public func times(_ parameter: OperationParameter) -> Operation 
```

#### Parameters

  - parameter: The amount to multiply

### `jitter(amplitude:minimumFrequency:maximumFrequency:)`

A signal with random fluctuations
This is useful for emulating jitter found in analogue equipment.

``` swift
public static func jitter(amplitude: OperationParameter = 0.5,
                              minimumFrequency: OperationParameter = 0.5,
                              maximumFrequency: OperationParameter = 4) -> Operation 
```

#### Parameters

  - amplitude: The amplitude of the line. Will produce values in the range of (+/-)amp. (Default: 0.5)
  - minimumFrequency: The minimum frequency of change in Hz. (Default: 0.5)
  - maximumFrequency: The maximum frequency of change in Hz. (Default: 4)

### `randomNumberPulse(minimum:maximum:updateFrequency:)`

Scaled noise sent through a classic sample and hold module.

``` swift
public static func randomNumberPulse(minimum: OperationParameter = 0,
                                         maximum: OperationParameter = 1,
                                         updateFrequency: OperationParameter = 10) -> Operation 
```

#### Parameters

  - minimum: Minimum value to use. (Default: 0)
  - maximum: Maximum value to use. (Default: 1)
  - updateFrequency: Frequency of randomization (in Hz) (Default: 10)

### `randomVertexPulse(minimum:maximum:updateFrequency:)`

Line segments with vertices at random points

``` swift
public static func randomVertexPulse(minimum: OperationParameter = 0,
                                         maximum: OperationParameter = 1,
                                         updateFrequency: OperationParameter = 3) -> Operation 
```

#### Parameters

  - minimum: Minimum value (Default: 0)
  - maximum: Maximum value (Default: 1)
  - updateFrequency: Frequency to change values. (Default: 3)

### `save(parameterIndex:)`

Save a value into the parameters array for using outside of the operation

``` swift
public func save(parameterIndex: Int) -> Operation 
```

#### Parameters

  - parameterIndex: Location in the parameters array to save this value

### `lineSegment(trigger:start:end:duration:)`

Line Segment to change values over time

``` swift
public static func lineSegment(
        trigger: Operation,
        start: OperationParameter,
        end: OperationParameter,
        duration: OperationParameter
        ) -> Operation 
```

#### Parameters

  - start: Starting value
  - end: Ending value
  - duration: Length of time

### `exponentialSegment(trigger:start:end:duration:)`

Exponential Segment to change values over time

``` swift
public static func exponentialSegment(
        trigger: Operation,
        start: OperationParameter,
        end: OperationParameter,
        duration: OperationParameter
        ) -> Operation 
```

#### Parameters

  - start: Starting value
  - end: Ending value
  - duration: Length of time

### `metronome(frequency:)`

Metro produces a series of 1-sample ticks at a regular rate. Typically, this
is used alongside trigger-driven modules.

``` swift
public static func metronome(frequency: OperationParameter = 2.0) -> Operation 
```

#### Parameters

  - frequency: The frequency to repeat. (Default: 2.0)

### `periodicTrigger(period:)`

Produce a set of triggers spaced apart by time.

``` swift
public static func periodicTrigger(period: OperationParameter = 1.0) -> Operation 
```

#### Parameters

  - period: Time between triggers (in seconds). Updates at the start of each trigger. (Default: 1.0)

### `portamento(halfDuration:)`

Portamento-style control signal smoothing
Useful for smoothing out low-resolution signals and applying glissando to
filters.

``` swift
public func portamento(halfDuration: OperationParameter = 0.02) -> Operation 
```

#### Parameters

  - input: Input audio signal
  - halfDuration: Duration which the curve will traverse half the distance towards the new value, then half as much again, etc., theoretically never reaching its asymptote. (Default: 0.02)

### `triggeredWithEnvelope(trigger:attack:hold:release:)`

Trigger based linear AHD envelope generator

``` swift
public func triggeredWithEnvelope(
        trigger: OperationParameter,
        attack: OperationParameter = 0.1,
        hold: OperationParameter = 0.3,
        release: OperationParameter = 0.2
        ) -> Operation 
```

#### Parameters

  - trigger: A triggering operation such as a metronome
  - attack: Attack duration, in seconds. (Default: 0.1)
  - hold: Hold duration, in seconds. (Default: 0.3)
  - release: Release duration, in seconds. (Default: 0.2)

### `toMono()`

Convert the operation to a mono operation

``` swift
public func toMono() -> Operation 
```

### `abs()`

Performs absolute value on the operation

``` swift
public func abs() -> Operation 
```

### `floor()`

Performs floor calculation on the operation

``` swift
public func floor() -> Operation 
```

### `fract()`

Returns the fractional part of the operation (as opposed to the integer part)

``` swift
public func fract() -> Operation 
```

### `log()`

Performs natural logarithm on the operation

``` swift
public func log() -> Operation 
```

### `log10()`

Performs Base 10 logarithm on the operation

``` swift
public func log10() -> Operation 
```

### `round()`

Rounds the operation to the nearest integer

``` swift
public func round() -> Operation 
```

### `midiNoteToFrequency()`

Returns a frequency for a given MIDI note number

``` swift
public func midiNoteToFrequency() -> Operation 
```
