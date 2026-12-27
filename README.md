# Twin Pad Sequencer

This step sequencer runs in your web browser and is played with one or two Novation Launchpads. It sends MIDI notes to synthesizers or a DAW. It is a single self-contained HTML file with vanilla JavaScript, no build step and no dependencies. It also works with mouse or touch only, with no Launchpad at all.

Current version: **v21**.

## Disclaimer
This app was created with AI assistance. The code is modified and edited manually as well. This app does not contain any trackers or malware and can run completely offline without any interaction with the internet. After asking for permission from the user, the software is able to interact with MIDI devices connected to or MIDI software running on the host system.
You use this app at your own risk. The creator of this app, Mark Dammer takes no liability for any damage to person, animal, property, hardware or software caused by the use of this software.

## Quick start

1. Open [twin-pad-sequencer-latest.html](https://mark-orion.github.io/Twin-Pad-Sequencer/twin-pad-sequencer-latest.html) directly in a browser **(best Chromium based like Chrome, Edge or Chromium)** (from the web, disk or from `localhost`). The browser needs Web MIDI and SysEx support. On iOS this requires the MIDIweb app.
2. Click **Connect MIDI** and allow MIDI access, including SysEx.
3. Open **MIDI devices** and choose the Launchpad **MIDI** port (not the **DAW** port) for Pad A, and for Pad B if you have a second pad. Choose the matching Launchpad model. Each track has its own **Instrument output** (settings row) that goes to your synthesizer, DAW or virtual MIDI port.
4. Press **Play** and start entering notes. To stop, press **Extend**, then **Play**.

On first connect the app tries to pick the ports for you: the first Launchpad for Pad A, the second for Pad B, and and leaves every track's instrument output on none: choose it per track (or load a saved file that contains the outputs). Automatic setup never uses a DAW port. The app makes no sound by itself.

## Features

### Sequencing
- **4 tracks**, each with **8 note lanes** and **16 steps**. Pad A shows steps 1–8 and Pad B shows steps 9–16.
- **Sequence length** of 1–16 steps **per track**. Notes beyond the length are kept and return when you lengthen the sequence. Changing the length never restarts playback.
- **Held notes** that last several steps.
- **Per-lane loop ranges** for polymetric patterns: every lane can loop over its own start and end step.
- **Five stepping modes** per track: forward, reverse, ping-pong, random and random walk. Any single lane can override the track's mode.
- **Jump:** hold a bottom-row pad to hold a track's playhead on that step (Jump all: all tracks). **Playhead reset** cues for a track or all tracks.
- **Per-step velocity, gate length and probability**, drawn on the pads or with exact on-screen sliders, also **per lane**. A master slider sets all 16 steps at once.
- **8 patterns per track**, cued or immediate switching, switching all tracks at once, copy between patterns and tracks.
- **Mutation:** a pattern can change itself while it plays by swapping random steps with all their notes and settings (every n-th run, 1–8 swaps).
- **Automatic pattern change:** pattern loops per track or for all tracks, with a repeat count per pattern (patterns with 0 repeats are skipped).
- **Cue:** while playing, changes to length, root, scale, octave, stepping mode, tempo division, mute, clear and shuffle can wait for the next loop of a track.
- **Mute** lanes, tracks, steps or the whole app. **Clear** a track, lane, step or everything. **Shuffle** the existing notes of a step, lane, track or all tracks.

### Pitch
- **Scales** per track: minor and major pentatonic, the seven diatonic modes (Ionian, Dorian, Phrygian, Lydian, Mixolydian, Aeolian, Locrian), **Chromatic** and **Drums** (General MIDI drum map). A shared **Root** note applies to all tracks, and each track can be shifted from it separately.
- **Sharps and flats** on the Chromatic scale. Lanes run C D E F G A B C. Single notes or whole lanes can be sharpened or flattened, following the rule that E and B cannot be sharpened and F and C cannot be flattened.
- **Octave control at four levels**, each from −3 to +3: per note, lane, track and All. The values are absolute and add up; shifted notes and lanes are marked in colour, and a dimmed Oct+ or Oct− button shows the selected track's shift.
- **Selection buttons** (Oct, Scale, Root, Div, Len): select a value, shown on the pad's note grid, then apply it to a note, step, lane, track or all tracks. An unused Div, Oct, Scale or Root selection cancels after 10 seconds.
- **Key mode:** both pads become keyboards or drum pads for the selected track, for playing by hand. Pad A sounds while held, Pad B latches or retriggers in step time.
- **Custom drum maps** (JSON): note, two-letter label and optional MIDI channel for each drum lane.
- **MIDI channel** and **instrument output** per track, so several instruments can play at once. Drums default to channel 10.

### Timing and sync
- Internal clock with lookahead scheduling using Web MIDI timestamps, 30–300 BPM. It runs in a Web Worker timer, so playback, LEDs and flashing continue in a background or minimized tab.
- **Tempo division per track:** 20 note values from 32nd notes to two whole notes, with triplets and dotted notes, for polyrhythms between tracks.
- **External MIDI clock** (24 PPQN) with Start, Continue and Stop messages from a chosen clock input.

### Hardware and interface
- **One or two Launchpads.** With one pad, a **Swap** button switches between steps 1–8 and 9–16 together with the second set of controls.
- **Supported models** (different models can be mixed):

  | Choice | Hardware |
  |---|---|
  | LP Mini MK3 | Launchpad Mini MK3 (default) |
  | LP X | Launchpad X |
  | LP Pro | Launchpad Pro and Pro MK2 |
  | LP X-Y Mode | Original Launchpad, X-Y layout |
  | LP Drum Mode | Original Launchpad, Drum Rack layout |

  The Launchpad Pro MK3 is not supported.
- **MIDI router:** up to eight routes forward notes, pitch bend, aftertouch, CC, clock / system realtime or all messages directly between connected devices, with an input channel filter and an optional forced output channel. Held notes are released when a route is changed or disabled. **Virtual track ports:** the sources Track 1–4 out copy a track's MIDI output without affecting its Instrument output, and the destinations Transpose (all tracks except drums) and Track 1–4 transpose accept Note On messages only (note 60 = no transposition, otherwise note − 60 semitones). Routes are numbered 1–8 with their own colours; eight matching toggle buttons on Pad A (options view) switch them on and off. Foldable section above Hardware controls.
- **Character display** on the pads shows selected values and the tempo. **LED brightness** and **MIDI channel** sliders are in the options view.
- **Everything on the hardware is also on screen.** The on-screen pads mirror the Launchpad LEDs and buttons, and the layout adapts to phones, tablets and desktops, including phone landscape.

### Saving
- **Autosave** in the browser a moment after every change, with automatic MIDI reconnect on load.
- **Save All**, **Save MIDI** (devices, models, clock, outputs, channels, drum map, MIDI router routes, LED brightness) and **Save Ptn** (patterns and everything else); one **Load** button reads whatever a file contains. Files from older versions load with defaults for anything new.
- **RESET** (in the Hardware controls section) clears everything immediately, without confirmation.

## Documentation

The full manual covers getting started, every button and mode, and a reference section (defaults, hardware buttons, scales, drum map, LED colours, protocols and the session file format):

- [Tutorial (HTML)](https://mark-orion.github.io/Twin-Pad-Sequencer/twin-pad-sequencer-tutorial-latest.html) The structured step by step tutorial. A good starting point for everyone.
- [Manual (Markdown)](manual.md) Manual in markdown format.
- [Online Manual (HTML)](https://mark-orion.github.io/Twin-Pad-Sequencer/index.html) The full manual in HTML format is included in the index.html file, together with the release notes.

## Files

| File | Purpose |
|---|---|
| `twin-pad-sequencer-latest.html` | The app (latest version) |
| `twin-pad-sequencer-latest.sha256` | SHA256 checksum for integrity checks |
| `twin-pad-sequencer-latest.md5` | MD5 checksum for integrity checks |
| `twin-pad-sequencer-NN.html` and checksums | Earlier numbered versions |
| `manual.md` | Manual (latest version) |
| `context-latest.md` | Project context and design notes (latest version) |
| `index.html` | HTML source of the Twin Pad homepage, manual and release notes |

## Known limitations

- Much of the newer functionality (including the Launchpad X, Pro, X-Y and Drum Mode protocols, Key mode, patterns, mutation and automatic pattern change) has been checked for syntax and in simulation but not yet widely tested on real hardware.
- Autosave uses `localStorage`, which is separate for `file://` and `localhost`. Use **Save** for backups.
- The Play button is only on the Pad A top row on screen, so it scrolls out of view with the pads.

## © Mark Dammer, Forres, Scotland 2026
### No obligation, but if you like Twin Pad, you can always buy me a coffee <https://buymeacoffee.com/markdammer>
