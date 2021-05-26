# SynthKick

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Kick Drum Synthesizer Instrument

``` swift
public class SynthKick: MIDIInstrument 
```

</dd>
</dl>

## Inheritance

`MIDIInstrument`

## Initializers

### `init(midiInputName:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Create the synth kick voice

``` swift
public override init(midiInputName: String? = nil) 
```

#### Parameters

  - midiInputName: Name of the instrument's MIDI input.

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
