# Fretboard Lab

An installable guitar practice app. It runs in the browser, installs to your phone or computer like a normal app, and works offline after the first visit.

## What's inside

- **Scales**: pentatonic, blues, the major modes, harmonic and melodic minor and more, as boxes, two-pattern connections and diagonal shapes, with tab and playback.
- **Fretboard**: every note on the neck, plus a note-finding quiz.
- **Chords**: open and barre chord library with a chord-change trainer.
- **Triads and arpeggios**: every inversion and shape, in any key.
- **Keys**: the chords in any major or minor key, and common progressions to play along with.
- **Jam**: pick a progression (or type your own) and the app writes a solo that targets the chord tones, with backing chords.
- **Licks and riffs**: phrasing licks, 54 original riffs, a lick workshop with thousands of generated licks, and traditional public-domain tunes. Tap any tab symbol to learn what it means and how to play it.
- **My tabs**: open your own Guitar Pro files (.gp3, .gp4, .gp5) and play them with a moving cursor, choose a track and section, loop and slow down. Tabs are stored only on your device.
- **Tools**: metronome, tap tempo and a tuning reference.
- Left-handed mode, 17 to 24 fret necks, and acoustic, clean, jazz, crunch, overdrive and lead tones. The electric tones play real recordings of the owner's guitar: every note from open to the 24th fret on all six strings, clean (`tones/clean/`) and overdriven (`tones/od/`).

## Put it online (GitHub Pages)

1. In this repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, and save.
3. After a minute the app is live at `https://matrobinson1993.github.io/Fretboard-Labs/`.

## Install it

- **Android (Chrome):** open the link, then tap **Install app** on the page, or the menu (⋮) → **Install app**.
- **iPhone / iPad (Safari):** open the link, tap **Share** → **Add to Home Screen**.
- **Windows / Mac / Linux (Chrome or Edge):** open the link and click the install icon in the address bar, or **Install app** on the page.

Once installed it opens in its own window and keeps working with no connection.

## Run it locally

Service workers need a web server, so don't open the file directly:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Updating

Edit `index.html` and push. When you change anything cached (`index.html` or the icons), bump `VERSION` in `sw.js` (for example `fretboard-lab-v2`) so installed copies pick up the new files.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, icons and colours used when installing |
| `sw.js` | Service worker that caches the app for offline use |
| `icons/` | App and home-screen icons |
| `tones/clean/`, `tones/od/` | Recorded clean and overdriven guitar: one MP3 per string (25 notes each) and `tone.json` with each note's measured pitch |

## Credits

The licks, riffs and generated exercises are original to this app. The traditional tunes are public-domain melodies arranged for guitar.
