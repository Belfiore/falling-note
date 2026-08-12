# Falling Note

A falling-note piano rhythm game in a single HTML file. Notes fall onto a hit line,
you trigger them with letter keys, and the game plays each note's real pitch on a
synthesised piano. You are performing the song, not tapping along to a recording.

## Run it

Double-click `falling-note.html`. That is the whole install.

No build step, no server, no accounts, no network at runtime. Everything (including
the piano itself) is synthesised in the Web Audio API, so the file works offline
from disk, forever. All progress lives in your browser's localStorage and can be
exported and re-imported as JSON from Settings.

## Playing

- Lanes are letter keys: `S D F J K L` on six lanes, `D F J K` on four (remappable).
- `Shift` is a sustain pedal. `Esc` pauses. `R` restarts. `?` shows all shortcuts.
- Hold notes sustain for as long as you actually hold the key, and release with a
  damper envelope when you let go.
- Accuracy shapes the sound: perfect hits ring out bright, weak hits sit back, and
  misses come out as a muted thud (configurable in Settings). Combos open up the
  backing filter, add reverb, and layer shimmer voices.
- First run walks you through latency calibration. Bluetooth audio adds real delay;
  the calibration absorbs it, for judgement and visuals both.

## Getting songs in

Three bundled public-domain charts: Ode to Joy, Korobeiniki, Fur Elise.
Everything else you import yourself:

- **MIDI**: drop any format 0/1 `.mid` file in the importer. The likely melody
  track is auto-ranked; audition and override before importing.
- **Virtual Piano sheets**: paste letter sheets (`t y u [8u] o | p`) straight in.
  Lowercase letters are notes, capitals are sharps, `[ ]` is a chord, spaces are
  gaps, `|` is a bar line. Live preview as you type.

The in-app "Where do I find songs?" tab explains both formats with examples.

## Tech notes

- Vanilla JS, Canvas 2D, Web Audio. No dependencies, no WebGL, no fonts loaded.
- All musical timing derives from `AudioContext.currentTime`; visuals recompute the
  playhead from the audio clock every frame and can never drift.
- The piano voice is five inharmonic partials with pitch-dependent stiffness and
  decay, a velocity-tracked hammer transient, per-pitch stereo placement, and a
  damper release. Velocity changes timbre, not just volume.
- A performance ladder degrades effects (bloom, particles, trails) under 50fps so
  timing always wins over looks.

## License

Code: MIT. Bundled melodies are public domain; their simple bass accompaniments
were written for this project and are public domain too.
