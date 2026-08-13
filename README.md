# Falling Note

A piano you type. Words fall toward a hit line; you type them, and every keystroke
comes out as a musically correct piano note at that note's real pitch. Most people
cannot play piano. Almost everyone can type. Your existing typing fluency becomes
musical fluency.

## Run it

Double-click `falling-note.html`. That is the whole install.

No build step, no server, no accounts, no network at runtime. The piano itself is
synthesised in the Web Audio API, so the file works offline from disk, forever. All
progress lives in your browser's localStorage and can be exported and re-imported
as JSON from Settings.

## How it plays

- Each group of melody notes becomes a real English word of the same length. Typing
  the word plays those notes, in order, at their own pitches.
- Only the FIRST letter of each word is timed against the music. Every letter after
  that fires the moment you press it: the backing stays on the grid, the melody
  floats over it. That is rubato, and it is what pianists actually do.
- Rhythm Assist (on by default) quantizes your keystrokes to the grid, so even
  erratic typing comes out musical. Turn it off in Settings for full rubato.
- Wrong letters never break the word or the song: the note plays muted, you hear
  the flub, and you carry on. Run out of time and the leftover notes play as a soft
  ornament instead of a hole in the melody.
- Hold the last key of a word when its note is long: the note sustains until you
  let go. `Shift` is a sustain pedal. On Expert, capital letters are accidentals
  and want `Shift` too.
- First run: a 30-second typing test picks your starting difficulty, then latency
  calibration, then a short guided run. Difficulties are labelled with the WPM they
  actually demand.

## Getting songs in

Three bundled public-domain charts: Ode to Joy, Korobeiniki, Fur Elise.

- **MIDI**: drop any format 0/1 `.mid` file in the importer. The likely melody
  track is auto-ranked; audition and override before importing.
- **Virtual Piano sheets**: paste letter sheets straight in, live preview included.
- **Lyric mode**: on the song setup screen, paste any text (lyrics, a poem) and you
  will type that instead of dictionary words while the melody bends around it.

## Tech notes

- One self-contained HTML file. Vanilla JS, Canvas 2D, Web Audio. No dependencies,
  no WebGL, no fonts loaded.
- All musical timing derives from `AudioContext.currentTime`; the visual playhead
  is recomputed from the audio clock every frame and can never drift.
- Letter matching uses `event.key`, so AZERTY, QWERTZ, Dvorak and Colemak all work;
  the painted on-screen keyboard is relabelled via layout detection or a manual
  picker in Settings.
- The piano voice: five inharmonic partials with pitch-dependent stiffness and
  decay, a velocity-tracked hammer transient, per-pitch stereo placement, damper
  release. Velocity changes timbre, not just volume.
- A ~3,200 word bank, binned by length, scored for hand alternation, row locality,
  and keyboard-direction correlation with the melody's contour.

## License

Code: MIT. Bundled melodies are public domain; their simple bass accompaniments
were written for this project and are public domain too.
