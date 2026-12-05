# Setlist Quick Start for Directors

Setlist is a pitch pipe and running order for an a cappella choir. In concert it gives the starting pitches for each song from a real piano, one tap at a time, with no internet connection. In rehearsal it adds the key, a keyboard, the ending chord, a tuner and, if your scores are on a server, the pitches at any bar of the song. This page gets you from a blank device to a concert in a few minutes.

[Launch Setlist →](https://dffmonolith.github.io/setlist/)  ·  [Page for your singers](JOIN.md)  ·  [About Setlist](../README.md)

## 1. Install it

1.  Open Setlist in Safari (iPhone or iPad) or any browser, while online.
2.  On an iPhone or iPad, tap **Share › Add to Home Screen**, then open it from the Home Screen.
3.  Wait for **“✓ offline ready”** beside the version number. It now runs with no connection, and keeps the screen awake while it's open (“☀ awake”).

The Home Screen app keeps its own storage, apart from Safari. To move a setlist between them, use **Edit › Paste/Copy Text** or a share link.

## 2. In concert

<img src="setlist-concert.jpg" alt="Setlist in concert: the song, its pitches, Play Chord, Stop and the metronome running" width="360">

The concert screen: pick the song, tap a pitch or Play Chord, and keep the tempo.

- **Setlist** picks the concert; **Select Song** and ← → step through the running order.
- Each starting pitch is a button. **▶ Play Chord** rolls them in the order you typed them (low to high, or one part's entrance first); **Stop** ends the sound. **Note Duration** and **Roll Speed** set how long and how spread out.
- **Metronome**: Visual (a flashing bar) or Sound, with big − and + for changing the tempo on the spot. The bar itself is Start/Stop.
- **Just for Me** plays everything about 20 dB quieter, for checking a pitch with the device at your ear.
- **🔒 Lock** hides everything a stray tap could change and adds a big **Next** button. Press and hold the lock bar for a second to unlock.
- The **Sound** button shows whether the audio is ready. If it ever turns red (“Fix sound”), one tap fixes it.

## 3. Make a setlist

Setlist comes with Indivisi's concert lists as examples. To make your own, tap **✎ Edit**.

- **+ New**, **Duplicate**, **Rename** and **Delete** manage the lists. One list per concert works well.
- **Songs** edits one song at a time: Title, Key, Starting Pitches, Tempo, Ending Chord and Notes (only the title and pitches are needed). Arrows reorder; ✎ edits; ✕ removes.
- **Paste/Copy Text** shows the whole list as plain text, one song a line. Paste a list from a spreadsheet or an email and tap Apply:

`Title | Key | Starting pitches | BPM | Ending chord | Notes`

A tempo can say which note gets the beat: `96/8` is eighth = 96, `60/2` half = 60, `110/4` quarter = 110, and a dot makes the beat dotted: `40/4.` is dotted quarter = 40 (for 6/8, 9/8 or 12/8). The metronome clicks that many a minute and shows the beat note under the number, and Play from here uses it (it wins over the score's own).

`Silent Night | C | C3, D4, E4, G4 | 96/8 | C3, C4, E4, G4 | breathe after "night"`

- **⇧ Share** sends the list as a link plus the text. Opening the link offers to add it. In the Home Screen app, paste the link into Paste/Copy Text and tap Apply.

## 4. Rehearsal Mode

Turn on **Rehearsal Mode** at the bottom for tools you don't want on stage. Turning it off (or locking) hides them again.

- The song's **key** in large type, and a four-octave **keyboard** (C2 to B5). The key's notes carry their scale degrees, the tonic is outlined, dots mark the starting pitches, and every key plays.
- **▶ End** plays the song's ending chord as a block, so you can check where the choir finished.
- **🎤 Tuner**: sing or hold a note and see its name and how many cents sharp or flat it is. The microphone is on only while the tuner is open.

<img src="setlist-rehearsal.jpg" alt="Rehearsal Mode: the tuner reading F4 +19 cents, the key of E-flat major and the keyboard" width="360">

Rehearsal Mode with the tuner open.

## 5. Scores and your singers

From the score reads your choir's MusicXML files (.mxl, .mxml, .musicxml) from a small PHP script on your own web host. The scores stay behind two passwords (tokens): one for you as director, one for your singers. Indivisi's server is set up this way; the script isn't in the public download yet.

1.  **Connect as director.** Edit › ♫ Scores › Connect, and enter the director token.
2.  **♫ Import from Scores** lists the scores and links each one to a song in the current setlist. A new score fills in the key, pitches, tempo and ending chord; for a song you've already typed, you choose Overwrite or Cancel, and the values you typed win unless you tick them. Either way the song is changed in place: there is only ever one entry for it.
3.  When a linked score changes on the server, a banner offers **Review**: the score's new values come ticked, so **Use the score's** takes them and **Keep mine** leaves the song as it is. Neither makes a copy.
4.  **Send join link** sends your singers a link (by text or email) that connects their Setlist to the scores. Send them the [page for singers](JOIN.md) with it. A setlist link from you connects them too.
5.  **Practice links** open one song straight into Rehearsal Mode, outside every setlist, so nothing in anyone's setlists changes. The link names the score file: `setlist.html#practice=Patapan.mxl`. Add `&t=` and the singers' token and it connects them too; `&title=` and `&bpm=` (like `86/2`) are optional. If the song is already in one of their setlists, its pitches and tempo are used. **My setlists** goes back.
6.  **Listen links** add `&listen=1` to a practice link and open the song as a simple player: the score's staff, **Start at** a bar, the part chips (All to begin with; a part plays loud over the others), **▶ Play** to the end, Pause, **■ Stop** and the speed. `&listen=A` (a part's short name) starts with that part brought out. **More controls** gives the whole of Rehearsal Mode.

<img src="setlist-edit.jpg" alt="Editing a setlist, connected as director, with Import from Scores, Send join link and the songs with score tags" width="360">

Editing a setlist, connected as director. Songs with a score are marked ♫ score.

## 6. From the score

In Rehearsal Mode, a song with a score shows **♫ From the score**. The scores are kept on the device, so this works offline too.

<img src="setlist-score.jpg" alt="From the score: A Lovely Rose at bar 41, the point cards, two bars on the staff with the beat lit, Bring out, Starting chord, Play from here, How far and Playback speed" width="360">

From the score: point cards on top, the bar on the staff, then Bring out and the two Play buttons.

- **Points**: a card for each likely starting place (rehearsal letters, fermatas, breaths, entries, key and tempo changes…), each with its bar, the reason and the chord. The song's End chord is the last card. Tap one to go there.
- The **staff** shows 1 bar, 2 bars, or just the chord (**Staff shows**, top right), with the words under it and the current beat lit. Tap a beat to start there, or a note to hear its part.
- Pick any bar and beat with − and +, or type the bar number.
- **Bring out** All, S, A, T or B: that part plays full, the others soft. With a part brought out, a row under it chooses **loud** (over the others), **only** (alone) or **off** (the others without it, for singing against), and **☆ My part** makes that part the one this device brings out in every song.
- **▶ Starting chord** plays everyone's note at this place; with a part brought out, that part's note follows by itself. **▶ Play from here** plays from that place at the song's tempo. Tap it again to pause, again to resume. To hear a little of what comes before, choose a **Lead-in** of 1 beat, 2 beats or 1 bar from the menu at the top right (it starts with No lead-in).
- **How far**: to the end of the phrase, a number of bars, or to the end. **Playback speed** runs from 50% to 150%. Under **Practice**, **Loop** plays it again and again until you stop it, and **Count-in** clicks one bar first.

## 7. Points: choosing and editing

<img src="setlist-points.jpg" alt="Point kinds open with fourteen checkboxes and counts, and Edit points with a cross on each card and a box for adding a point" width="360">

Point kinds (with this song's counts) and Edit points, on the director's device.

- **Point kinds** is one checklist for every song: start of the song, rehearsal letters, double bars, repeats, key, meter and tempo changes, a tempo, after a fermata, everyone breathes or rests, paired entries, a part comes in, new sentence, new line of text. Turn a kind off and those cards go from every song.
- **✎ Edit points** changes one song. ✕ on a card hides it (with Undo, and a Hidden list to bring it back). To add your own, go to the bar and beat, type a label, and tap **+ Point at m. N, beat B**.
- **A song with no score** gets a **♫ Points** box in Rehearsal Mode instead, with a **Start** card (the song's starting pitches) and an **End** card (its End chord). Tap **✎ Edit points** to add your own between them: a label (“B”, “Verse 2”), a bar number if you like, and the pitches. Type the pitches (F3, Ab3, C4, F4) or tap them on the keyboard below; tap a key again to take its note out. Tap a point to change it, ✕ to delete it (with Undo). Tap a card, then **Starting chord**, to hear it.
- Your choices go to the server and reach your singers the next time their Setlist starts. A singer can choose their own point kinds on their own device.

## 8. Good to know

- New versions download in the background and wait behind an **update ready** button, so an update never lands in the middle of a concert.
- On iOS 16.4 and later, the pitches play even with the Silent switch on.
- Everything is stored on the device. Copy a list out with Paste/Copy Text if you want a backup.
