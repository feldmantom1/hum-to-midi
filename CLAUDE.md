# מהראש ל-MIDI (hum-to-midi)

A Hebrew, mobile-first web app: hum, sing, beatbox or tap pads, and build a song out of layers (synth, bass, guitar, piano/chords, drums, vocals). Exports MIDI per layer (for Ableton and other DAWs) and an MP3 mix. Everything runs in the browser: no server, recordings never leave the phone. Hosted on GitHub Pages from this repo.

Owner: Tom. He builds this to use himself (capture a melody from his head, build the base, move it to Ableton) and wants it to work for beginners too. He may want to earn money from it later.

## Working with Tom

- Reply in Hebrew. Keep it short and clear, plain words, say where to start. Long technical explanations confuse him.
- Never use the long dash (em dash or en dash) in anything written for him, including UI text and docs. Use commas, periods, colons or a regular hyphen.
- Big task: make sure the goal is clear, show a short plan first, and at the end say what was checked.
- Test as a phone user before reporting (see Tests). Don't claim something works without running it.
- Don't change designs he said he likes (list below). When unsure, ask.
- When he is about to put the site live for real users, remind him to run a security check first: secret keys in code, passwords not hashed, admin pages open, forms without rate limits, CSRF/CORS, unfamiliar packages, user files readable by everyone. Back up before each fix.

## Files

```
index.html            the built site (GitHub Pages serves this). Generated, don't edit by hand.
sw.js                 service worker: opens offline, page is network-first so updates arrive at once
manifest.webmanifest  home-screen install (icon, full screen)
icon*.png, icon.svg   icons
src/
  index3.src.html     page template with /*CSS*/ /*LAME*/ /*ENGINE*/ /*CORE*/ /*UI*/ /*HELP*/ slots
  app3.css            all styles
  engine.js           audio analysis: YIN pitch, note splitting, tempo, key detection (E.detectKey), musicalDecode, drum hits from beatbox, MIDI writer, scales (E.SCALES)
  core3.js            state S, playback P (play/stop), sections, recording analysis (addFromAudio), voices (renderVoice, PSOLA), key change, storage (IndexedDB), export (buildZip, exportMp3, renderMix)
  ui3.js              all screens and interaction
  help3.js            screen help, help bot (QA list), first-visit tour. Calls boot() at the very end.
  vendor/lame.min.js  MP3 encoder (lamejs, LGPL-3.0)
  build.py            builds index.html
tests/                phone-user tests (Playwright), see tests/README.md
```

## Build and test

```
python3 src/build.py              # writes index.html (commit it, that is what the live site serves)
python3 src/build.py --preview    # writes src/preview.html without the offline/install parts
sh tests/run_all.sh               # builds, serves on :8765, runs every test; each should print "errors none"
```

Tests need `pip install playwright` and a Chrome (`playwright install chromium`, or `CHROME=/path/to/chrome`). They use a 390x844 touch viewport and a fake microphone (`tests/audio/hum.wav`).

If you change caching in sw.js, bump the `CACHE` name inside it.

## How the app behaves (decided with Tom, keep it this way)

- **No loops.** Every layer plays once through the whole song. `fillSong()` writes patterns out to the song length, `fitBars()` keeps layer length equal to the song after part edits.
- **Tempo** is guessed only from the first recording in an empty song (`songIsEmpty()`), or never if set to "קבוע". After that only the user changes it.
- **Key** is detected once, from the first recording, then locked (`S.keyAuto = false`, `S.keyFrom = "auto" | "manual"`). If the user picked a key first, it is never guessed. A manual key change moves the whole song (`changeKey()` / `keyMapper()`): same mode = transpose, other mode = same scale step. Drums don't move. Vocals are pitch-shifted the nearest way (max 6 half steps, a warning above 3). "↶ חזור ל-..." restores exactly.
- **Gradual volume**: home page, long press a layer inside a part, then "↗ הגבר בהדרגה" / "↘ הנמך בהדרגה" on the whole part or its last 4 or 2 bars (`cellFade()`). Stored as note velocity (`vel0` keeps the original), so it goes to Ableton. Softer notes are drawn paler.
- **Recording from the dashed line** ("זמזם אותי", "תופף אותי", "הקלט אותי") uses the song's tempo with count-in and metronome. After a take: "↺ נסה שוב" (undo and record the same spot again) or "✓ השאר".
- **Grid**: the canvas paints only a window about 3 screens wide around what is visible (`.roll-size` spacer gives the scroll length, `canvas._bx` is the window start; pointer math adds `_bx`). The drum page's layer strips work the same way. The view follows the playhead while playing, and pauses following for 1.5 s after a touch.
- **Part dividers** appear only on the bottom scrub bar, not on the grids. Tapping the scrub bar plays from there.
- **Strip at the top of an instrument page**: one tap mutes a layer, double tap opens it.
- **Help**: "עזרה" (home) and "?" (in each screen's header) explain that screen and offer its short tour. The round chat button at bottom left (home) is the help bot, with ready answers (QA list in help3.js). Hebrew matching strips prefix letters and final-letter forms. A real AI bot was postponed: it needs a server so no API key sits in the page.
- **First visit**: new users get a short tour per screen (home 7 steps, instrument 5, drums 4), with "דלג". Returning users never see it and open their last project. localStorage: `hm-intro`, `hm-new`, `hm-tour-<name>`.
- **Saving**: projects live in the browser (IndexedDB) on that device. "הוסף למסך הבית" keeps them from being cleared on iPhone.

## Designs Tom likes (don't change without asking)

- Drum grid styled exactly like the instrument grids (rows, colors, columns, glow on playing notes). No letters on drum hits.
- On the drum page, the other layers are pinned on top in a slim, solid strip.
- The "הבא" label on the dashed-line control stays "הבא".
- Button names "זמזם אותי", "תופף אותי", "הקלט אותי".

## Open items

- MIDI import from Ableton (to change key, then export back): asked about, not built.
- Help bot with real AI: later, needs a small server.
- Drum page full re-render takes about 0.2 s on a 96-bar song (desktop); could be windowed like the grid.
- Vocals moved more than 3 half steps sound less natural.
- "נתוני אימון" export collects corrected hums for a future model. There is no ML model in the app; detection is classic signal processing.
- Money: nothing decided yet.
