# Chordman

A silent real-time MIDI chord monitor for standalone MPC. It identifies chords
when three or more pitch classes are held and provides visual performance
guides for bass, guitar and piano.

**Free download:** [Releases](https://github.com/Gintetico/Chordman-Releases/releases)

![Bass mode preview](docs/TUI-BASS.png)

- Large chord symbol, notes, bass note and alternative interpretation.
- Bass fretboard with note names and scale degrees; guitar chord positions;
  piano voicing and harmonic-extension suggestions.
- Harmonic memory estimates the key and context from incoming MIDI.
- Holds the last chord when playback stops; RESET MEMORY clears the learned
  context. The physical double-STOP action is not exposed by the SDK.
- Intentionally silent audio output. Use a separate instrument track for sound.

## Installation

The SDK package contains both armv7 (Gen1/Force) and aarch64 (Gen2) binaries.
Requires MPC OS 3.10.1 or later with External Plugin Support enabled.
Extract the release ZIP and copy the entire `Gintetico - VST - Chordman`
folder into the device's `VST2 Plugins` folder, then rescan/restart as needed.
Load Chordman as a plugin instrument receiving the MIDI notes to monitor.

## Testing

The owner reported successful hardware testing of the first release
(ChordScope 0.1.0, MPC Live Gen1). Version 0.2.0 has passed the SDK validation
and a native software-host test; the latest version has not yet been verified
on physical hardware. The images here are rendered previews, not device photos.

[More previews: Guitar](docs/TUI-GUITAR.png) · [Piano](docs/TUI-PIANO.png)

## Support and license

Report issues in [GitHub Issues](https://github.com/Gintetico/Chordman-Releases/issues).
Freeware, closed source. See [LICENSE.txt](LICENSE.txt).
