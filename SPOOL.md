<p align="center"><img src="assets/logo/spool-logo.svg" alt="SPOOL" width="420"></p>

# SPOOL 1.1

**Dub and drone for the M-VAVE FM-1.** SPOOL is [SLOOP 2.8.5](SLOOP.md) with an echo you can play, rooms you can feed, drones that ring by themselves, drums that sit behind the beat, and eight sections instead of four. The name is SLOOP rearranged, and what a tape echo runs on.

The new parts do three things. They make the effects playable: an echo that bends, wears and feeds back under your hands. They build size: drones, octaves below, and rooms you play a sound back into. And they loosen the timing: drums and tracks that sit ahead of or behind the beat, and loops that change from one pass to the next.

Everything SLOOP does is still here and works the same way, so [SLOOP.md](SLOOP.md) and [GUIDE.md](GUIDE.md) still apply, except for where some pages are: see [Finding your way](#finding-your-way-one-screen-per-job). This page covers only what is new.

> **Status: 1.1 is new.** SPOOL 1.0 runs on a real FM-1. 1.1 has passed all its tests on computers, but nobody has confirmed it on an FM-1 yet. Save a backup before you install it.

> **Nothing changes until you turn it on.** With every new setting where it starts, SPOOL's sound is identical to SLOOP 2.8.5, sample for sample. The one exception is the metronome, which is about half as loud (GLO → TIME → LEVEL).

## Finding your way: one screen per job

FX, GLO, EDIT and ARP used to be long rows of pages, four knobs at a time. Now the pages that belong together share **one screen, a row each**, so you see up to 16 settings at once.

- **Tap the button** for its next screen. The names under the rows show which ones there are: **TRACK, ECHO, ROOM**.
- **Turn SELECT** to move down the rows. The four knobs work on the lit row.
- **Turn a knob** and its value shows large under the rows.

| Tap | Screen | Rows: KNOB 1, 2, 3, 4 |
| --- | --- | --- |
| **FX** | **TRACK**: the selected track | DST, CHO, DLY, REV · INSRT and its three values · FILT, INMIX (the insert's dry / wet) · SLICER, which opens its own picture |
| | **ECHO** | SEND, TIME, FDBK, MIX · TAPE, WARBL, AGE, COLR · EQ LO, EQ MID, EQ HI, HEAR · TOREV, THROW, MUTE |
| | **ROOM** | SEND, ROOM, SIZE, DAMP · LOW, DIRT, MIC, AIR · WIDTH, GLUE, MORPH · the chorus: SEND, CRT, CDP |
| **GLO** | **TIME** | BPM, SWING, CLICK, LEVEL (the metronome's) · LATE1, LATE2, LATE3, HUMAN · TUNE, TEMPR, ROLL |
| | **MIX** | FILT, DUST, DUCK (the same knobs as with FX held) · the drums: LVL, REV, DLY · TEXTURE, two rows |
| | **SETUP** | MIDI, three rows · SYNC, USB or processor load |
| **EDIT** | **SOUND** | the sound's eight values, two rows · VCE, GLD, GLMOD, PRIO · ALLOC, DTUNE, PAN, MUTE. ANALOG and FM6 have one more screen |
| **ARP** | **ARP** | MODE, RATE, OCT, GATE · SWG, PROB, HOLD, ORD |

**SEND** is how much the *selected track* gives to the echo, the room or the chorus. Pick another track and it shows that one's. On the drum track it is the drums'. ENV, LFO, SEL, SEQ and SAVE are as they were.

New pages elsewhere:

| Where | KNOB 1 | KNOB 2 | KNOB 3 | KNOB 4 |
| --- | --- | --- | --- | --- |
| **SAVE → BOUNCE** | SLOT | BARS | AS | BOUNC (turn twice) |
| **DRUMS → SOUND** | sound | TUNE | DECAY | LEVEL |
| **DRUMS → SENDS** | sound | echo on / off | reverb on / off | PAN |
| **DRUMS → FEEL** | sound | LATE | SWING | HUMAN |
| **DRUMS → SYNTH** (SYN kits) | sound | which value | the value | start from a factory sound |
| **EDIT → PATCH** (FM6) | operator or voice | which value | the value | STORE |

**Still too many?** HOME menu → SCREEN → **PAGES: MAIN** keeps the rows a loop needs and hides the rest. They keep working.

## Dub: the echo as an instrument

**Start here.** Tap **FX** until **ECHO** is lit. The whole echo is on that screen.

1. Pick a track with ALGORITHM and turn **SEND** (KNOB 1) up to about 50 %. Many sounds, and the drums, send nothing until you do.
2. On the same row, set **TIME** and **FDBK** (how many repeats). 65 to 80 % is a good place for dub.
3. SELECT one row down: **TAPE** to about 60 %, then **WARBL** and **AGE** to taste.
4. Or leave SEND at 0 and hold **FX + OCT+** to throw single notes into the echo.

If you turn TAPE, WARBL, AGE or TOREV up while the track sends nothing, the screen says **NO ECHO: SEND IS 0**.

- **TAPE** turns the clean delay into a tape loop. Change TIME or the tempo and the pitch bends as the tape catches up. Each repeat gets darker, thinner and more saturated.
- **WARBL** makes the tape's speed wander, so the repeats waver in pitch: a slow seasick swing with a faster flutter on it. Around 30 % is a worn machine. At full it bends by more than half a semitone each way.
- **AGE** wears the tape out: the echo gets duller, distorts, and drops out for a moment now and then. It adds no hiss.
- **EQ LO, EQ MID, EQ HI** shape the sound *before* it goes into the echo. The dry sound is not touched. All the way down takes most of that part out, all the way up doubles it. EQ LO at the bottom keeps the bass out of the repeats, a classic dub move. The bands meet around 700 Hz.
- **HEAR** picks what comes out. **DRY** silences the echo, and it keeps running underneath, so BOTH brings it back mid-phrase. **ECHO** silences the dry sound of every track that sends, and leaves its repeats (and its reverb, if it has some). It is for playing with and for checking your settings: put it back to **BOTH** if tracks seem to be missing. While it is not on BOTH, the top of the screen says **DRY** or **ECHO**.
- **FDBK past about 88 %**, with TAPE up, makes the echo feed itself. It is held at about the level of a sound you play. **To stop a runaway echo, turn FDBK down or press STOP.** After STOP it dies away over some seconds. PLAY, or a turn of FDBK, lets it feed itself again.
- **TOREV** sends the echo on into the reverb, so each repeat goes further away.
- **THROW: TRACK** makes the REV / ECHO throws (FX + OCT− / OCT+) catch the selected track only, not the whole mix.
- **MUTE: DUB** makes a mute cut the dry sound and leave its echoes ringing.
- **DRUMS → SENDS** takes single drum sounds out of the echo or the reverb: snare in, kick out.

WARBL and AGE work with TAPE at 0 too. The EQ, WARBL, AGE and HEAR are kept with your project.

## Church: playing back into a room

All of it is on **FX → ROOM**.

- **ROOM**: **HALL** is SLOOP's reverb. **CHRCH** is a large stone room. **SPRNG** is a spring tank, with the drip.
- **LOW** feeds the room an octave down as well. **DIRT** distorts what goes into it. The dry sound stays clean, which is the reamping trick.
- **MIC** moves the microphones back, from near to far (CHRCH only).
- **AIR** steps every track but the selected one back into the room. Select the singer, and the band moves behind.
- **WIDTH** narrows or widens the mix. **GLUE** presses it all through one compressor: quiet things come up, loud things hold still.

## Four new inserts

One insert per track, drums included, with dry / wet on **INMIX**, one row down.

| Type | What it is | Values |
| --- | --- | --- |
| **SUB** | the same part an octave down | DIRT, TONE, SQSH (how hard it is squashed) |
| **DRONE** | four strings that ring with whatever you play | TUNE (ROOT, 5TH, 4TH, MINOR, MAJOR, 2ND, 7TH, NOTE), RING, TONE |
| **SMASH** | a crushed room compressor, good on drums | SMASH, PUNCH, PUMP |
| **TAPE** | a worn cassette | WOW, FLUTR, AGE |

DRONE tunes to the key set on the SEL page. On **NOTE** it follows the last note instead. **RING above 95 %** howls like an amp feeding back, and dies away about five seconds after the track stops.

## Feel: behind the beat

- **LATE1–3** move a synth track early or late. **DRUMS → FEEL** does the same for each drum sound, and gives each its own swing: straight hats over a dragging snare.
- **HUMAN** puts every hit slightly off, in time and force. It is different every pass.
- **CHANCE**, in the step sheet (hold **OCT+** on a step), is how often a step plays.
- **2ND TIME**, on the sheet's FILL row, plays a step on every other pass only.

## Tuning

**TEMPR: PURE** tunes chords and drones to the key on the SEL page with no beating, the way pipes and fiddles over a drone sit. **LOOSE** leaves every note a few cents out, like a band that tuned by ear.

## Eight sections, faster to save

- Hold **SAVE**. White keys **1–4** play sections A–D and **9–12** play **E–H**.
- Keys **5–8** store into A–D as before. For any section: key **15**, then the section's key.
- **You can save and load while the music plays.** What you store is kept in memory until you stop, and the screen says **STOP TO KEEP**. After you stop, SPOOL waits for the echo and the reverb to fade (12 seconds at most), writes it, and says **SAVED, OK TO TURN OFF**. Switch off before that and it is lost.
- **A pattern per track:** hold SAVE and turn **KNOB 1–4** to give that track the pattern it has in another section. It brings the notes only, not the sound.
- **MORPH** (FX → ROOM) glides from one section's sound to the next over 1 to 32 bars.

## Bounce: more than four tracks

**SAVE → BOUNCE** records your loop, effects included, into one of your four sample slots.

- **BED** plays it back under the mix, in time and following the tempo. All four tracks are free again.
- **LOOP** makes it a sound for a track. An octave down, it plays at half speed.
- **CHOPS** cuts it into 16 pieces, one per drum key.

It plays the loop once before recording, so the tail of the last bar is there at the first. Then the music stops while it writes. If the slot is in use, it asks first. Long loops are recorded at a lower quality to fit: at 90 BPM, 1 bar is full quality, 4 bars is a quarter of it, and 8 bars is too long.

## Seven new sounds

After SLOOP's own in the PRESETS list: **DUB BASS, WORN EP, HARMONIUM, HURDYGURDY, TRON STR, ONDES, FEEDBACK**.

## Starting points

**Drone: a wall from one chord.** HARMONIUM on track 1, holding root and fifth. HURDYGURDY on track 2, one low note. TEMPR PURE, ROOM CHRCH, LOW 60 %, DIRT 40 %, MIC well up. Bounce four bars as a BED, then play over it. MORPH 16 bars into a section with everything up.

**Dub: the echo as an instrument.** DUB BASS and a dry kit. TAPE 60 %, WARBL 25 %, AGE 30 %, EQ LO down, TIME 1/8D, TOREV 40 %, THROW TRACK, MUTE DUB. Take the kick out of the echo (DRUMS → SENDS). Mute the drums for a bar and let the echoes play. AIR 30 % with the lead selected.

**Behind the beat: the grid is a suggestion.** Boom-bap kit. Snare LATE −1 or −2 (rushing), hats SWING off, kick LATE +1, HUMAN 20 %. WORN EP a little late on LATE2. SMASH on the drums at half mix. Bounce a bar as CHOPS and replay it out of order.

**Driving: tight and tense.** PLUCK BASS with SOFT drive, straight eighths. FEEDBACK holding one note through the verse. SPRNG on the reverb, GLUE 50 %. Leave HUMAN near 10 %: tight, not perfect.

**Quiet, then loud.** STEEL GTR with INSERT TAPE in section A. In section B the same part with FUZZ and FEEDBACK under it. MORPH off, so it hits at once.

**Drift: a loop that never quite repeats.** ONDES as the lead with a long GLIDE. WORN EP with a CHANCE of 70 % on some steps, 2ND TIME on others. GRAIN from a bounced LOOP an octave down. TEMPR LOOSE.

These settings are only starting points. Change them by ear.

## Try it without an FM-1

`sh tools/sim/run.sh` runs the whole firmware on your computer, with its screen, knobs, buttons, keys and sound. Open **http://127.0.0.1:8792** in a browser. It has six example loops to start from. It needs a C compiler and Python 3 with Pillow. It does not show the FM-1's processor limit, USB or MIDI.

## Before you install: back up

1. Connect the FM-1 by USB and open an editor in Chrome or Edge: [SPOOL's](https://seanmcmanus13.github.io/spool/webapp/editor/) if it runs SLOOP or SPOOL now, otherwise the one made for its firmware.
2. In SPOOL's editor: **Connect**, then **Song & sections**, then **Save a backup**. Keep the file somewhere safe. It holds your loop, sections, presets, kits and samples.

## Install

1. Open the **[SPOOL install page](https://seanmcmanus13.github.io/spool/)** in Chrome or Edge on a computer.
2. Plug the FM-1 straight in with a USB data cable, and close every other app and tab that uses MIDI.
3. Press **INSTALL** and allow MIDI.
4. Wait for *Done*. The FM-1 restarts on the SPOOL logo. Don't unplug it before that.

To install your own build ([BUILDING.md](BUILDING.md)) from a terminal, in this folder:

```
pip3 install mido python-rtmidi
python3 tools/fm1_install.py build/felucca.fwsc
```

Your sections, presets, samples and settings from SLOOP 2.8.5 load as they are.

## If something goes wrong

- **The install was cut off:** the FM-1 stays in update mode. Run the install again and it finishes.
- **It starts but misbehaves, or doesn't start:** hold **OCT−** alone while switching on (USB RESCUE), then install SLOOP or SPOOL again.
- **It does nothing at all:** recovery needs [FM-1-transporter](https://github.com/kurogedelic/FM-1-transporter).
- **Notes drop out in a busy mix:** the FM-1 watches its own load and fades out the least important note when it is nearly full. Bounce some parts, or turn off an insert.

**Going back to SPOOL 1.0:** download [spool-1.0.fwsc](https://github.com/seanmcmanus13/spool/raw/1bd3492/docs/firmware/spool-1.0.fwsc) and install it from a terminal, as above, with that file in place of `build/felucca.fwsc`.

**Going back to SLOOP:** install SLOOP 2.8.5 the same way. It opens A–D and does not see E–H. Copy what you need into A–D first.

Custom firmware is installed at your own risk. No warranty.

## Credits and licence

SPOOL is based on [SLOOP](https://github.com/isod89/sloop-fm1) by isod89, which is based on [Felucca](https://github.com/hugelton/Felucca) by Leo Kuroshita / Hügelton Instruments. All of [SLOOP's credits](SLOOP.md#rescue-going-back-credits) apply. GPL-3.0.

M-VAVE and FM-1 are trademarks of their owners.
