<p align="center"><img src="docs/icon.png" width="128" alt="Fret Coach icon: four beat lights round a guitar pick"></p>

# Fret Coach

A free guitar practice app. It listens to your guitar through your audio interface and tells you, strum by strum, whether you were early, late or right on the beat.

**Fret Coach is completely free**: no ads, no account, no subscription, nothing to buy. I built it to help me practise and I'm sharing it in case it helps you too.

## Download

Get it from the [latest release](https://github.com/jezmaghuyop/fret-coach/releases/latest):

| Computer | File |
|---|---|
| Mac with Apple Silicon (M1 or later) | `Fret-Coach-<version>-mac-arm64.dmg` |
| Mac with Intel | `Fret-Coach-<version>-mac-x64.dmg` |
| Windows 10 or 11 (64-bit) | `Fret-Coach-Setup-<version>-win-x64.exe` |

Not sure which Mac you have? Apple menu → *About This Mac*: "Chip: Apple M…" means Apple Silicon.

You need a way to plug your guitar into the computer: an audio interface or a USB guitar processor. When the app opens, a short tour shows you around. Then open **Setup**, choose your input and calibrate once.

### First launch

The builds are not signed with a paid developer certificate, so the first launch needs one extra step:

- **Mac:** open the `.dmg` and drag Fret Coach to Applications. The first time, macOS says it cannot check the app: click *Done*, then open *System Settings → Privacy & Security* and click *Open Anyway*. Allow the microphone when asked, so the app can hear your interface.
- **Windows:** run the installer. If SmartScreen says "Windows protected your PC", click *More info* → *Run anyway*. The Windows build is new and has not been tested on many PCs yet.

To update, install the new version over the old one. Your progress is kept.

## Problems or ideas?

[Open an issue](https://github.com/jezmaghuyop/fret-coach/issues) and say which computer you're on.

## Support

If Fret Coach helps you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/jezmaghuyop). It's completely optional; the app stays free either way.

## A quick tour

Screenshots come from the built-in self-test, which feeds the metronome back in as if it were a guitar, so the sidebar shows *Self-test: metronome loopback* where your interface name would be.

### App tour

The first time you open Fret Coach, a short guided tour walks you through every page in plain words: it opens each page, dims everything else and points at the one thing to know. **Skip tour** closes it, **Esc** too, and you can replay it any time with **App tour** on Home.

![The App Tour on its calibration step](docs/screenshots/app-tour.png)

### Home

Your starting point. The big play button starts a metronome run straight away. The cards below lead into each section, and the right column shows your level, today's goals (calibrate, practise a minute, one quiz round), your recent activity and the next badge to earn.

![Home](docs/screenshots/home.png)

### Timing coach

Practise against the metronome. Every strum lights up as **early**, **on the beat** or **late**, and the meter shows by how many milliseconds. The right column sums up the run: your tendency (early, centred or late), how consistent you are, and the early, on-beat and late counts. Turn on the speed trainer to raise the tempo after each clean stretch. The fretboard below can show a key, scale or chord chart while you play.

![Timing coach mid-run](docs/screenshots/timing-coach.png)

### Patterns

Something to play against the click. Choose **Rhythm** (chord strums), **Lead** (single notes) or **Songs**, then a level from Beginner to Advanced, then a number from 1 to 10. The details box tells you what the pattern is and what to watch for.

- **Play** previews the pattern with the click so you can hear how it fits. No guitar or interface is needed.
- **Start** (top right) counts you in with a big 4-3-2-1 and scores your timing as you play along.
- The step grid shows every 8th or 16th note. ↓ and ↑ mark the strum direction, and `G·5` means G string, 5th fret.

![Patterns count-in](docs/screenshots/patterns-count-in.png)

While a pattern plays, the current step is highlighted. On the fretboard, green shows what to hold right now: the note for Lead, the whole chord shape for Rhythm.

![Patterns with the green fretboard highlight](docs/screenshots/patterns.png)

### Songs

Full songs as chord charts, section by section, from Knockin' on Heaven's Door to Hotel California. Untick sections in the **Sections** card to practise only some of them. Here only the verses and refrains of Let It Be are ticked, so the app plays 9 of its 13 sections in the song's order. The chart highlights the bar you're on, and the strum grid underneath shows that bar's strums. **Loop** repeats the selection. The charts have chords and structure only, no lyrics.

![Songs: Let It Be, verses and refrains only](docs/screenshots/songs.png)

### Song play-along

Practise against a real song from your computer. The app finds the beats, and you can correct them on the waveform. It can slow the song down without changing its pitch, loop a section, and score your strums against the beat. The song file stays on your computer; only the beat map and chord chart are saved.

![Song play-along](docs/screenshots/song-play-along.png)

### Scales & modes

The seven modes on the fretboard, in any key, labelled by note name or interval. Each mode is compared with major or natural minor: diamonds mark the notes that give it its colour. **Hear it** plays a drone and a chord loop so you can hear the mode's sound. The quizzes test your ear and your fretboard knowledge for extra XP.

![Scales & modes](docs/screenshots/scales-and-modes.png)

### Progress

Your level, runs, daily streak and badges, plus the practice log with each run's tempo, strums, on-beat percentage, tendency and stars. **Export my data** saves everything to a file, and **Import** restores it, for example to move from the browser to the desktop app.

![Progress](docs/screenshots/progress.png)

### Setup

Choose your audio interface and input channel, set the strum sensitivity, then calibrate once. **Watch how** plays a demo of what to do. During calibration, a row of cells shows each strum being caught, so you can see straight away whether you're strumming on every click. Calibration measures your interface's delay so the scores are fair.

![Setup with a finished calibration](docs/screenshots/setup.png)

### Light theme

The System / Dark / Light switch at the foot of the sidebar. System follows your computer's setting.

![Home in the light theme](docs/screenshots/home-light.png)

---

This repository holds the app's downloads. The source code is private.
