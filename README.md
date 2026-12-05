# Setlist

Starting pitches and a metronome for an a cappella choir, built to run on stage during a concert, and a rehearsal partner for the director and the singers.

**Live app:** https://dffmonolith.github.io/setlist/

<img src="docs/setlist-concert.jpg" alt="Setlist in concert: starting pitches and the metronome" width="260"> <img src="docs/setlist-score.jpg" alt="From the score: point cards, the bar on the staff, Bring out and Play from here" width="260"> <img src="docs/setlist-rehearsal.jpg" alt="Rehearsal Mode: the tuner, the key and a four-octave keyboard" width="260">

**Guides:** [Quick start for directors](docs/QUICKSTART.md) · [For singers: using the join link](docs/JOIN.md)

Setlist has two modes. **In concert** it's a pitch pipe and running order: one tap gives the choir its starting pitches, the next moves on to the next song, and nothing else is on screen to get in the way.

**Rehearsal Mode** adds the tools you want at rehearsal but not on stage. A director can run a rehearsal without an accompanist at the piano, and a singer can practise alone:

- **Restart anywhere.** Jump to a rehearsal letter, a fermata, a breath, a part's entrance, or any bar and beat, and play everyone's starting chord there, then your own note.
- **Hear the music from that spot**, with your part loud over the others, alone, or left out so you can sing against the rest. Loop a passage, slow it down to 50%, or count yourself in.
- **Know where you are**: the key in large type and a keyboard with the scale's notes and the starting pitches marked. Every key plays, so any pitch is one tap away.
- **Check the pitch**: the song's ending chord on one button, and a tuner that shows how many cents sharp or flat a held note is.

The bar-by-bar tools read the choir's own MusicXML scores (see Scores server below); songs with no score can still have hand-made restart points. Turning Rehearsal Mode off, or locking the screen for the concert, hides it all again.

## Features

- Gives the group its starting pitches for each song from an embedded piano sample library, so once it's loaded it works with no internet connection. Play Chord rolls them in the order they're listed, so a song can sound one part's entrance first.
- Steps through the concert's running order with one tap.
- Keeps several named setlists, one per concert. Pick one at the top of the screen; the newest concert built into the file becomes the current one when it first arrives.
- Each setlist (titles, keys, starting pitches, tempo, ending chord) is plain delimited text. You can edit it in place or paste in a whole new one. A tempo can name its beat note: `96/8` is eighth = 96, `60/2` half = 60, `40/4.` dotted quarter = 40.
- Rehearsal Mode names the song's key in large type ("D minor") and shows a four-octave piano keyboard (C2 to B5, the same for every song): the key's notes are named and marked with their scale degree (I, ii, iii … or i, ii°, III … in minor), the tonic is outlined, dots mark the starting pitches, and every key plays, accidentals included.
- Metronome (visual or audible) with large tap targets for adjusting tempo mid-performance.
- Optional ending chord per song: the **▶ End** button plays it as a block chord, so you can check where the choir finished (the end is often in another key).
- **Tuner**: sing or hold a note and see its name and how many cents sharp or flat it is. The microphone is on only while the tuner is open. It reads one pitch, so with the whole choir singing it follows the loudest voice.
- **From the score** (needs a scores server, see below): for songs linked to the choir's MusicXML scores, a row of **point cards** marks the likely starting places (rehearsal letters, fermatas, everyone breathing, a part coming in, key and tempo changes…), each with its bar, the reason and the chord; the song's End chord is the last card. Pick any bar and beat; the staff shows one or two bars with the words and the beat lit, and a tap on a beat or a note starts there or plays that part. **Bring out** one part **loud** over the others, **only** (alone) or **off** (left out, to sing against the rest); **My part** keeps a singer's part brought out in every song. Play the **Starting chord** (then the brought-out part's own note), or **Play from here** for a phrase, a number of bars or to the end (a **Lead-in** menu: none, 1 beat, 2 beats or 1 bar before the place), with Pause/Resume, **Loop**, a **Count-in** bar of clicks, and a **Playback speed** from 50% to 150%. Scores are kept on the device, so this works offline too.
- **Points for the whole choir**: the director picks which **point kinds** count (one checklist for every song) and can hide or add points in a song on any beat (**✎ Edit points**). A song with no score can have points too: a label, an optional bar number, and pitches typed or tapped on the keyboard. The choices sync to every singer's device; a singer can still choose their own kinds.
- **Join link**: the director sends one link; a singer taps it and is connected to the scores with Rehearsal Mode on.
- **Concert lock** (🔒 Lock): hides everything a stray tap could change and adds a big Next button; press and hold the lock bar to unlock.
- **Just for Me**: plays everything about 20 dB quieter, for checking a pitch with the device at your ear. It always starts off.
- **Share** a setlist (Edit → Share): sends a link plus the plain text. Opening the link offers to add the setlist; in the installed app, paste the link into Paste/Copy Text and tap Apply.
- Keeps the screen awake while the app is open ("☀ awake" by the version number).

Single self-contained HTML file in vanilla JS and the Web Audio API, with no build step and no dependencies. Piano: the Salamander Grand Piano samples (Alexander Holm, CC BY 3.0), embedded.

## Scores server

From the score, point syncing and join links talk to a small PHP endpoint on the choir's own web host, which serves the MusicXML files (.mxl, .mxml, .musicxml) behind two tokens: one for the director, one for singers. That endpoint isn't in this repository yet; everything else in the app works without it.

**Practice links** open one song straight into Rehearsal Mode, outside every setlist (nothing is saved to a setlist): `setlist.html#practice=<score file>`, optionally with `&t=<singers' token>` (connects the device, never over a director), `&title=` and `&bpm=` (e.g. `86/2`). The song's values come from those hints, then a song on the device already linked to that score, then the score itself. Another site (a choir's repertoire page, say) can link to Setlist this way without Setlist knowing anything about it.

**Listen links** (2.71) add `&listen=1` to a practice link: Setlist opens as a simple player (the staff, Start at a bar, the part chips starting on All with a chosen part loud, ▶ Play to the end / Pause / ■ Stop, Playback speed). `&listen=<part>` (S, A, T, B, Bar…) starts with that part brought out. More controls switches to the full Rehearsal Mode. It plays live from the score, so there are no audio files to make or keep up to date.

## Install on iPhone / iPad (works offline)

1. Open the live app in Safari while online.
2. Tap Share → **Add to Home Screen**.
3. Launch it from the home-screen icon once while still online. When "✓ offline ready" appears next to the version number, it's fully cached and will run with no connection.

On iOS 16.4+ the pitches play even with the Ring/Silent switch on.

Note: on iOS the home-screen app keeps its own storage, separate from Safari, so a setlist edited in Safari won't appear in the installed app (and vice versa). Copy it across with Edit Setlist → Paste/Copy Text.

You can still save `setlist.html` and open it directly as a file; it just won't get the home-screen install or auto-updates that way.

## Releasing a new version

Bump `CACHE_VERSION` in `sw.js` (and the version tag in `setlist.html`). To ship a new concert, add an entry with a new `id` to `BUILTIN_SETLISTS` in `setlist.html` (mark it `isDefault: true` to make it current when it arrives); changing an existing entry won't reach devices that already have it. Installed copies download the new version in the background and show an **update ready ↻** button; nothing switches over until someone taps it or fully closes and reopens the app, so an update never lands mid-concert.
