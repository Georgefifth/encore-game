# ENCORE — a one-button concert stage

Press any key — or tap anywhere — and the house lights come up. Every on-beat tap plays the
next note of the melody and adds an instrument to your band: bass, keys, lead, then choir.
Miss a beat and a fuse blows in the amp stack; three blown fuses end the show with your score
on a concert ticket. One more press starts the encore, against your own best.

Built for Minimum Hack, Track 2: One-Button Wonder (also aiming at the under-100 KB and
100%-offline bonus prizes).

## Try it in 10 seconds

Open **https://minimum-hack.vercel.app** (no account, no install), press any key once, then
tap as each expanding ring reaches the amber circle.

## The whole app is one file

`public/index.html` **is** the product: a single hand-authored file of **98,651 bytes** —
under the 100 KB limit (`wc -c public/index.html`) — with no framework, no build step, and
zero requests to any other server. The music is synthesized live in your browser from a
hand-authored pentatonic progression; there are no audio files, and the game still plays
offline from a saved copy.

## Run it locally

```bash
git clone https://github.com/Georgefifth/encore-game
cd encore-game
python3 -m http.server 4173 --directory public
```

Open http://localhost:4173 — or open `public/index.html` straight from disk (`file://`).

## How a run works

- **One control, in every state.** Any key or tap starts the show, plays the notes, and calls
  the encore. No other button exists in the game.
- **Timing builds the arrangement.** On-time taps (±180 ms; ±70 ms is "Perfect") light BASS
  at streak four, KEYS at eight, LEAD at fourteen, CHOIR at twenty; at thirty the stage enters
  Fever. A miss plays a sour note, blows one of three fuses and resets the streak; three end
  the run at the ticket: score, best streak, band size. Your best stays on your device
  (localStorage).
- **Fast tapping is absorbed on purpose.** Presses under about half a second apart count as
  one, so a third rapid tap in a row can be quietly absorbed even when its ring was in the
  window. Treat the button like an instrument, not a machine gun.
- **No sound? The show goes on.** If the browser blocks audio, the game still plays and says
  so on stage: "No sound on this device — the show goes on."
- **Nothing is simulated.** Every number on screen is live game state; every sound is
  synthesized the moment you hear it.

The shipped file passes 37 automated headless-browser checks — start flow, judgement
windows, band milestones, miss economy, offline and `file://` operation, one-control rule
(`scripts/app_test.mjs` in the [build log](https://github.com/Georgefifth/encore)).

## Credits

MIT licensed — see LICENSE. The display typeface (Alfa Slab One, SIL OFL 1.1) is embedded as
a subsetted WOFF2 with its full license text included in the file. Deployed on Vercel.
