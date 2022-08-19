# ComputedParameter

A computed parameter differs from a regular parameter in that it only exists within an operation
(unlike float, doubles, and ints which have a value outside of an operation)

``` swift
public protocol ComputedParameter: OperationParameter 
```

## Inheritance

[`OperationParameter`](./OperationParameter)

## Default Implementations

### `delay(time:feedback:)`

Add a delay to an incoming signal with optional feedback.

``` swift
public func delay(time: Double = 1.0, feedback: OperationParameter = 0.0) -> Operation 
```

#### Parameters

  - time: Delay time, in seconds. (Default: 1.0, Range: 0 - 10)
  - feedback: Feedback amount. (Default: 0.0, Range: 0 - 1)

### `smoothDelay(time:feedback:samples:maximumDelayTime:)`

Smooth variable delay line without varispeed pitch.

``` swift
public func smoothDelay(time: OperationParameter = 1.0,
                            feedback: OperationParameter = 0.0,
                            samples: Int = 1_024,
                            maximumDelayTime: Double = 5.0) -> Operation 
```

#### Parameters

  - time: Delay time (in seconds) that can be changed during performance. This value must not exceed the maximum delay time. (Default: 1.0, Minimum: 0.0, Maximum: 10.0)
  - samples: Interpolation samples (Default: 1024)
  - feedback: Feedback amount. Should be a value between 0-1. (Default: 0.0, Minimum: 0.0, Maximum: 1.0)
  - maximumDelayTime: The maximum delay time, in seconds. (Default: 5.0, Minimum: 0.0, Maximum: 10.0)

### `variableDelay(time:feedback:maximumDelayTime:)`

A delay line with cubic interpolation.

``` swift
public func variableDelay(time: OperationParameter = 1.0,
                              feedback: OperationParameter = 0.0,
                              maximumDelayTime: Double = 5.0) -> Operation 
```

#### Parameters

  - time: Delay time (in seconds) that can be changed during performance. This value must not exceed the maximum delay time. (Default: 1.0, Minimum: 0.0, Maximum: 10.0)
  - feedback: Feedback amount. Should be a value between 0-1. (Default: 0.0, Minimum: 0.0, Maximum: 1.0)
  - maximumDelayTime: The maximum delay time, in seconds. (Default: 5.0, Minimum: 0.0, Maximum: 10.0)

### `bitCrush(bitDepth:sampleRate:)`

This will digitally degrade a signal.

``` swift
public func bitCrush(bitDepth: OperationParameter = 8,
                         sampleRate: OperationParameter = 10_000) -> Operation 
```

#### Parameters

  - bitDepth: The bit depth of signal output. Typically in range (1-24). Non-integer values are OK. (Default: 8, Minimum: 1, Maximum: 24)
  - sampleRate: The sample rate of signal output. (Default: 10000, Minimum: 0.0, Maximum: 20000.0)

### `clip(_:)`

Clips a signal to a predefined limit, in a "soft" manner.

``` swift
public func clip(_ limit: OperationParameter = 1.0) -> Operation 
```

#### Parameters

  - limit: Threshold / limiting value. (Default: 1.0, Minimum: 0.0, Maximum: 1.0)

### `distort(pregain:postgain:positiveShapeParameter:negativeShapeParameter:)`

Distortion using a modified hyperbolic tangent function.

``` swift
public func distort(pregain: OperationParameter = 2.0,
                        postgain: OperationParameter = 0.5,
                        positiveShapeParameter: OperationParameter = 0.0,
                        negativeShapeParameter: OperationParameter = 0.0) -> Operation 
```

#### Parameters

  - pregain: Determines the amount of gain applied to the signal before waveshaping. A value of 1 gives slight distortion. (Default: 2.0, Minimum: 0.0, Maximum: 10.0)
  - postgain: Gain applied after waveshaping (Default: 0.5, Minimum: 0.0, Maximum: 10.0)
  - positiveShapeParameter: Shape of the positive part of the signal. A value of 0 gets a flat clip. (Default: 0.0, Minimum: -10.0, Maximum: 10.0)
  - negativeShapeParameter: Like the positive shape parameter, only for the negative part. (Default: 0.0, Minimum: -10.0, Maximum: 10.0)

### `autoWah(wah:amplitude:)`

An automatic wah effect, ported from Guitarix via Faust.

``` swift
public func autoWah(wah: OperationParameter = 0, amplitude: OperationParameter = 0.1) -> Operation 
```

#### Parameters

  - wah: Wah Amount (Default: 0, Minimum: 0, Maximum: 1)
  - amplitude: Overall level (Default: 0.1, Minimum: 0, Maximum: 1)

### `dcBlock()`

Implements the DC blocking filter Y\[i\] = X\[i\] - X\[i-1\] + (igain \* Y\[i-1\])
Based on work by Perry Cook.

``` swift
public func dcBlock() -> Operation 
```

#### Parameters

  - input: Input audio signal

### `highPassButterworthFilter(cutoffFrequency:)`

These filters are Butterworth second-order IIR filters. They offer an almost
flat passband and very good precision and stopband attenuation.

``` swift
public func highPassButterworthFilter(cutoffFrequency: OperationParameter = 500) -> Operation 
```

#### Parameters

  - cutoffFrequency: Cutoff frequency. (in Hertz) (Default: 500, Minimum: 12.0, Maximum: 20000.0)

### `highPassFilter(halfPowerPoint:)`

A complement to the LowPassFilter.

``` swift
public func highPassFilter(halfPowerPoint: OperationParameter = 1_000) -> Operation 
```

#### Parameters

  - halfPowerPoint: Half-Power Point in Hertz. Half power is defined as peak power / square root of 2. (Default: 1000, Minimum: 12.0, Maximum: 20000.0)

### `korgLowPassFilter(cutoffFrequency:resonance:saturation:)`

Analogue model of the Korg 35 Lowpass Filter

``` swift
public func korgLowPassFilter(cutoffFrequency: OperationParameter = 1_000.0,
                                  resonance: OperationParameter = 1.0,
                                  saturation: OperationParameter = 0.0) -> Operation 
```

#### Parameters

  - input: Input audio signal
  - cutoffFrequency: Filter cutoff (Default: 1000.0, Minimum: 0.0, Maximum: 22050.0)
  - resonance: Filter resonance (should be between 0-2) (Default: 1.0, Minimum: 0.0, Maximum: 2.0)
  - saturation: Filter saturation. (Default: 0.0, Minimum: 0.0, Maximum: 10.0)

#### Returns

Operation

### `lowPassButterworthFilter(cutoffFrequency:)`

These filters are Butterworth second-order IIR filters. They offer an almost
flat passband and very good precision and stopband attenuation.

``` swift
public func lowPassButterworthFilter(cutoffFrequency: OperationParameter = 1_000) -> Operation 
```

#### Parameters

  - cutoffFrequency: Cutoff frequency. (in Hertz) (Default: 1000, Minimum: 12.0, Maximum: 20000.0)

### `lowPassFilter(halfPowerPoint:)`

A first-order recursive low-pass filter with variable frequency response.

``` swift
public func lowPassFilter(halfPowerPoint: OperationParameter = 1_000) -> Operation 
```

#### Parameters

  - halfPowerPoint: The response curve's half-power point, in Hertz. Half power is defined as peak power / root 2. (Default: 1000, Minimum: 12.0, Maximum: 20000.0)

### `modalResonanceFilter(frequency:qualityFactor:)`

A modal resonance filter used for modal synthesis. Plucked and bell sounds
can be created using  passing an impulse through a combination of modal
filters.

``` swift
public func modalResonanceFilter(frequency: OperationParameter = 500.0,
                                     qualityFactor: OperationParameter = 50.0) -> Operation 
```

#### Parameters

  - frequency: Resonant frequency of the filter. (Default: 500.0, Minimum: 12.0, Maximum: 20000.0)
  - qualityFactor: Quality factor of the filter. Roughly equal to Q/frequency. (Default: 50.0, Minimum: 0.0, Maximum: 100.0)

### `moogLadderFilter(cutoffFrequency:resonance:)`

Moog Ladder is an new digital implementation of the Moog ladder filter based
on the work of Antti Huovilainen, described in the paper "Non-Linear Digital
Implementation of the Moog Ladder Filter" (Proceedings of DaFX04, Univ of
Napoli). This implementation is probably a more accurate digital
representation of the original analogue filter.

``` swift
public func moogLadderFilter(cutoffFrequency: OperationParameter = 1_000,
                                 resonance: OperationParameter = 0.5) -> Operation 
```

#### Parameters

  - cutoffFrequency: Filter cutoff frequency. (Default: 1000, Minimum: 12.0, Maximum: 20000.0)
  - resonance: Resonance, generally \< 1, but not limited to it. Higher than 1 resonance values might cause aliasing, analogue synths generally allow resonances to be above 1. (Default: 0.5, Minimum: 0.0, Maximum: 2.0)

### `resonantFilter(frequency:bandwidth:)`

A second-order resonant filter.

``` swift
public func resonantFilter(frequency: OperationParameter = 4_000.0,
                               bandwidth: OperationParameter = 1_000.0) -> Operation 
```

#### Parameters

  - frequency: The center frequency of the filter, or frequency position of the peak response (defaults to 4000 Hz).
  - bandwidth: The bandwidth of the filter (the Hz difference between the upper and lower half-power points (defaults to 1000 Hz).

### `stringResonator(frequency:feedback:)`

A modal resonance filter used for modal synthesis. Plucked and bell sounds
can be created using  passing an impulse through a combination of modal
filters.

``` swift
public func stringResonator(frequency: OperationParameter = 100.0,
                                feedback: OperationParameter = 0.95) -> Operation 
```

#### Parameters

  - frequency: Fundamental frequency of the filter. (Default: 100.0, Minimum: 12.0, Maximum: 20000.0)
  - feedback: Feedback gain. A value close to 1 creates a slower decay and a more pronounced resonance. Small values may leave the input signal unaffected. Depending on the filter frequency, typical values are \> .9.  Default 0.95

### `threePoleLowPassFilter(distortion:cutoffFrequency:resonance:)`

3-pole (18 db/oct slope) Low-Pass filter with resonance and tanh distortion.

``` swift
public func threePoleLowPassFilter(distortion: OperationParameter = 0.5,
                                       cutoffFrequency: OperationParameter = 1_500,
                                       resonance: OperationParameter = 0.5) -> Operation 
```

#### Parameters

  - input: Input audio signal
  - distortion: Distortion amount.  Zero gives a clean output. Greater than zero adds tanh distortion controlled by the filter parameters, in such a way that both low cutoff and high resonance increase the distortion amount. (Default: 0.5, Minimum: 0.0, Maximum: 2.0)
  - cutoffFrequency: Filter cutoff frequency in Hertz. (Default: 1500, Minimum: 12.0, Maximum: 20000.0)
  - resonance: Resonance. Usually a value in the range 0-1. A value of 1.0 will self oscillate at the cutoff frequency. Values slightly greater than 1 are possible for more sustained oscillation and an “overdrive” effect. (Default: 0.5, Minimum: 0.0, Maximum: 2.0)

### `reverberateWithChowning()`

This is was built using the JC reverb implementation found in FAUST. According
to the source code, the specifications for this implementation were found on
an old SAIL DART backup tape.
This class is derived from the CLM JCRev function, which is based on the use
of networks of simple allpass and comb delay filters.  This class implements
three series allpass units, followed by four parallel comb filters, and two
decorrelation delay lines in parallel at the output.

``` swift
public func reverberateWithChowning() -> Operation 
```

### `reverberateWithCombFilter(reverbDuration:loopDuration:)`

This filter reiterates input with an echo density determined by
loopDuration. The attenuation rate is independent and is determined by
reverbDuration, the reverberation duration (defined as the time in seconds
for a signal to decay to 1/1000, or 60dB down from its original amplitude).
Output from a comb filter will appear only after loopDuration seconds.

``` swift
public func reverberateWithCombFilter(reverbDuration: OperationParameter = 1.0,
                                          loopDuration: OperationParameter = 0.1) -> Operation 
```

#### Parameters

  - reverbDuration: The time in seconds for a signal to decay to 1/1000, or 60dB from its original amplitude. (aka RT-60). (Default: 1.0, Minimum: 0.0, Maximum: 10.0)
  - loopDuration: The loop time of the filter, in seconds. This can also be thought of as the delay time. Determines frequency response curve, loopDuration \* sr/2 peaks spaced evenly between 0 and sr/2. (Default: 0.1, Minimum: 0.0, Maximum: 1.0)

### `reverberateWithCostello(feedback:cutoffFrequency:)`

8 delay line stereo FDN reverb, with feedback matrix based upon physical
modeling scattering junction of 8 lossless waveguides of equal
characteristic impedance.

``` swift
public func reverberateWithCostello(feedback: OperationParameter = 0.6,
                                        cutoffFrequency: OperationParameter = 4_000) -> StereoOperation 
```

#### Parameters

  - feedback: Feedback level in the range 0 to 1. 0.6 gives a good small 'live' room sound, 0.8 a small hall, and 0.9 a large hall. A setting of exactly 1 means infinite length, while higher values will make the opcode unstable. (Default: 0.6, Minimum: 0.0, Maximum: 1.0)
  - cutoffFrequency: Low-pass cutoff frequency. (Default: 4000, Minimum: 12.0, Maximum: 20000.0)

### `reverberateWithFlatFrequencyResponse(reverbDuration:loopDuration:)`

This filter reiterates the input with an echo density determined by loop
time. The attenuation rate is independent and is determined by the
reverberation time (defined as the time in seconds for a signal to decay to
1/1000, or 60dB down from its original amplitude).  Output will begin to
appear immediately.

``` swift
public func reverberateWithFlatFrequencyResponse(reverbDuration: OperationParameter = 0.5,
                                                     loopDuration: Double = 0.1) -> Operation 
```

#### Parameters

  - reverbDuration: The duration in seconds for a signal to decay to 1/1000, or 60dB down from its original amplitude. (Default: 0.5, Minimum: 0, Maximum: 10)
  - loopDuration: The loop duration of the filter, in seconds. This can also be thought of as the delay time or “echo density” of the reverberation. (Default: 0.1, Minimum: 0, Maximum: 1)

### `trackedAmplitude(_:)`

Tracked amplitude

``` swift
public func trackedAmplitude(_ trackedAmplitude: OperationParameter = 0) -> Operation 
```

#### Parameters

  - input: Input audio signal

### `pan(_:)`

Panner

``` swift
public func pan(_ pan: OperationParameter = 0) -> StereoOperation 
```

#### Parameters

  - input: Input audio signal
  - pan: Panning. A value of -1 is hard left, and a value of 1 is hard right, and 0 is center. (Default: 0, Minimum: -1, Maximum: 1)

### `stereoPan(_:)`

Stereo Panner

``` swift
public func stereoPan(_ pan: OperationParameter = 0) -> StereoOperation 
```

#### Parameters

  - input: Input stereo audio signal
  - pan: Panning. A value of -1 is hard left, and a value of 1 is hard right, and 0 is center. (Default: 0, Minimum: -1, Maximum: 1)

### `pitchShift(semitones:)`

Alter the average frequency of signal

``` swift
public func pitchShift(semitones: OperationParameter = 0) -> Operation 
```

#### Parameters

  - semitones: Amount of shift
