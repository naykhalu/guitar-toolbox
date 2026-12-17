# Guitar Toolbox 🎸

Ko Zaw Gyi's personal guitar page: chord song library, guitar tuner, and metronome.
One static site — host free on GitHub Pages or Vercel.

## Features
- **Songs** — chord + lyrics in text form, search, transpose (+/−), auto-scroll.
  Chords are written in `[brackets]` before the syllable they fall on, in `songs.js`.
- **Tuner** — microphone pitch detection (autocorrelation), standard tuning E A D G B e,
  cents meter. Needs HTTPS (GitHub Pages / Vercel provide it) and mic permission.
- **Metronome** — 40–220 BPM, tap tempo, 2/3/4/6 beats, accent on beat 1.

## Adding a song
Send pwagyi a photo/screenshot of the chord sheet; it gets converted to text
and added to `songs.js`, then pushed. Or edit `songs.js` directly:

```js
{ title: "...", artist: "...", key: "G",
  body: `[G]lyrics... [C]more lyrics...` }
```

## Ideas for later
- Chord diagrams, capo helper, strumming patterns, practice log
