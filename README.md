# Bloomer

> **Now part of BACKLINE.** This tool also lives in BACKLINE, one app with all of
> Garry's music tools: https://dogmaticvox.github.io/backline/tools/bloomer/ (moving to
> backline.garryhall.me). This standalone app keeps working. Its page shows a
> banner linking there, which can be closed for 14 days. To remove it, delete the
> `backline-move` block in `index.html`.

A neon, installable PWA for sketching chord progressions — everything runs on your
device, nothing is uploaded. Inspired by the Telepathic Instruments Orchid: a
single-octave root keyboard, combinable chord-type and modifier buttons, a voicing
dial for inversions, four performance modes, and a recordable/loopable progression.

Sibling to [Clipper](https://github.com/dogmaticvox/Clipper),
[Shifter](https://github.com/dogmaticvox/Shifter) and
[CipherDeck](https://github.com/dogmaticvox/CipherDeck): same theme, same card
layout, same no-build-step plumbing.

**Features**

- 🎹 **Root keyboard** — single octave, 12 keys, press-and-hold to sound a chord —
  every chord sounds with an extra bass note one octave below the root
- 🎼 **Chord type** — Major, Minor, Sus, Diminished, plus four dominant-family
  formulas (7, add9, 7♯9, 7♯11) — single-select across both rows
- ➕ **Modifiers** — 6, m7, Maj7, 9 — stack freely; a bare "9" implies m7 underneath it
  automatically, standard jazz-convention style
- 🎸 **Slash chords** — a 12-note grid substitutes any note for the bass, for any
  chord/bass combination
- 🎛️ **Voicing dial** — inverts the chord tone by tone; a full cycle naturally lands
  you a register up or down
- 🥁 **Performance modes** — Block, Alt bass/chord, Strum, Arpeggiate (up / down / up-down)
- ⏺️ **Record** — capture whatever you're holding (root, type, modifiers, voicing,
  performance mode, and how long you held it) into a progression
- 🔁 **Progression playback** — replays each chord through the exact same
  resolve → voice → performance-mode pipeline used live, with an optional loop
- ⏩ **Speed & chord length** — a SPEED slider (25–200%) scales the whole
  progression, strums and arps included; tap any chord to lengthen or shorten
  it in half-beat steps
- 📴 **Offline-first** — installs to your home screen and works with no connection

## Install on your phone

1. Enable hosting once: repo **Settings → Pages → Source: GitHub Actions** (the included
   workflow deploys automatically on every push to `main`).
2. Open **https://dogmaticvox.github.io/Bloomer/** on your phone.
3. Add it to your home screen:
   - **Android/Chrome**: tap the install prompt, or ⋮ menu → *Add to Home screen*
   - **iOS/Safari**: Share sheet → *Add to Home Screen*

## Using it

Press and hold a root key to sound a chord built from the current type + modifiers,
voiced by the dial, and played through the selected performance mode. Press **REC**,
then play a few chords — each one is captured the moment you let go, with a chip
appended to the progression list (✕ to drop a mistake). **PLAY** replays the whole
thing; **LOOP** repeats it. Tap a chord in the list to open its length editor
(−/+ snap it onto a half-beat grid at the tempo it was recorded at), and use
**SPEED** to play the whole progression slower or faster — both take effect on
the next chord, even mid-loop.

## Local development

No build step — it's plain HTML/CSS/JS. Serve the folder over HTTP and open it:

```sh
python3 -m http.server 8080
# → http://localhost:8080
```

The chord theory engine, voicing dial, performance-mode planner and chord-state
pipeline are pure ES modules with no audio or DOM dependency, so they're fully
testable without a browser:

```sh
node --test test/*.test.mjs
```

## How it works

- **Chord resolution** (`js/chord-theory.js`) is a single pure function,
  `resolveChord(root, type, modifiers)`, that starts from a base triad and adds each
  modifier's interval on top, de-duplicating by pitch class. It's root-relative and
  has no notion of octave — that's the voicing engine's job. Four dominant-family
  formulas (7, add9, 7♯9, 7♯11) live alongside Major/Minor/Sus/Dim as alternate
  `type` values rather than modifiers — two of them drop the 5th outright, which
  only makes sense as a complete recipe, not something layered on top of a triad.
- **Chord state → notes** (`js/chord-state.js`) always adds a bass note one octave
  below the root; a slash pick (`js/chord-state.js`, wired from the Slash grid in
  the UI) substitutes that bass note's pitch class instead, still an octave down —
  giving any chord/bass combination without touching the upper voicing.
- **Voicing** (`js/voicing.js`) walks a chord through inversions one dial-step at a
  time: each step moves whichever note is currently most extreme (lowest, for a
  step up) into the opposite octave. A full inversion cycle is just that same rule
  applied once per chord tone, so extreme dial values naturally produce new
  registers with no separate "cycle complete" logic.
- **Performance modes** (`js/performance-modes.js`) turn a voiced chord into a
  schedule — a list of note onsets for Block/Alt-bass/Strum, or an ordered,
  repeating note cycle for Arp — as a pure function with no timing side effects.
- **Audio** runs on [Tone.js](https://tonejs.github.io/) (vendored at
  `js/vendor/tone.js`), with `Tone.PolySynth` as the voice. Every time in the app
  is AudioContext time (`Tone.now()`) — one clock for live play, arps and
  recorded playback, with no Transport position to keep in sync. Audio is
  unlocked on the gestures phones actually accept (a tap's release, not its
  press), and a press that lands before audio is running is held until it is.
- **Recording** (`js/progression.js`) snapshots the full chord state plus how long it
  was held (and the tempo, so lengths can be edited in beats). Playback schedules
  one chord at a time, reading the list and speed afresh each step. Playback re-runs every recorded chord through the exact same
  trigger/release functions used live, so a looped progression sounds identical to
  how it was played.
- `sw.js` precaches every asset, Tone.js included, so the installed app works fully
  offline.
