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

- Most notes fall as SINGLE LETTERS, each one timed against the beat like a proper
  rhythm game. Only a genuinely fast flurry of notes becomes a WORD: type its first
  letter on time, then the rest at your own pace. Letters are the tune, words are
  the flourishes.
- The bright band at the bottom is the actual timing window, and it pulses on every
  beat. Hit inside it; the centre line is Perfect. Nothing waits for you: a note
  ignored past its window is a miss and falls on by.
- Fast words typed at the melody's own tempo earn an IN TEMPO bonus. Perfect hits
  sound brighter, not just louder, and feed a separate Perfect streak counter.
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

Sixteen bundled public-domain charts across Starters, Classical, Ragtime,
Shanties & Jigs, and Game Music (several are excerpts, marked as such). Songs
carry flavour word packs: sea words for shanties, concert words for classical.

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
