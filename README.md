# yo-galaxy-00

Zero-dependency standalone WebGL2 GPU FBO particle synthesizer (**67,000 particles** `268×250` × 15-slice history trails, Gaussian bloom, autonomous 3-axis spin) paired with a `shih1/spiral`-inspired Web Audio synth inside a minimal Bloom-style UI.

## Controls (`Controls` popover, closed on load)
- **Tone**: Interactive Waveform Morph (`Sine ↔ Triangle ↔ Saw ↔ Square`) + Filter (`LP / HP / BP / NT`, `Cutoff`, `Q` with live curve)
- **Shape**: Interactive 4-node ADSR Envelope + Mixer (`Volume`, `Reverb ON/OFF`, `Mix`, `Decay`)
- **Scale**: Microtonal Tuning (`12 / 19 / 24 / 31-TET`) + Key Color Mode (`Piano / Interval / Octave / Mono`) + `Shuffle`

## Play
Open `index.html` in any WebGL2-capable browser. Play via collapsible on-screen `Keys`, QWERTY (`A`–`'`, `Z`/`X` octave shift, `Space` sustain), or Web MIDI.
