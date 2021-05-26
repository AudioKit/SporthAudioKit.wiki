# SynthSnare

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Snare Drum Synthesizer Instrument

``` swift
public class SynthSnare: MIDIInstrument 
```

</dd>
</dl>

## Inheritance

`MIDIInstrument`

## Initializers

### `init(duration:resonance:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create the synth snare voice

``` swift
public init(duration: Double = 0.143, resonance: AUValue = 0.9) 
```

</dd>
</dl>

## Methods

### `play(noteNumber:velocity:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Function to start, play, or activate the node, all do the same thing

``` swift
public func play(noteNumber: MIDINoteNumber, velocity: MIDIVelocity = 127, channel: MIDIChannel = 0) 
```

</dd>
</dl>

### `stop(noteNumber:channel:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Unneeded stop function since the sounds all decay quickly

``` swift
public func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel = 0) 
```

</dd>
</dl>
