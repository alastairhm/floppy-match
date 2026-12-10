# Floppy Match

A timed match-three puzzle game played with a box of old floppy disks. Swap neighbouring disks to line up three or more of a colour, beat the clock, and unlock 5¼" disks, USB sticks and hard disks as your score climbs.

The whole game is a single `index.html` file: no build step, no dependencies beyond Google Fonts.

It grew out of the *Falling Floppies* screensaver (itself based on `floppies.py`, the 10 PRINT style floppy-disk tiling generator), which now plays as the game's start screen.

## Play

**Play online:** <https://alastairhm.github.io/floppy-match/>

Or open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Works with mouse or touch: tap a disk then a neighbour, or drag a disk towards a neighbour.

## Rules

- **Match:** line up 3+ disks of the same colour in a row or column. They clear, score points and new disks fall in from the top. Chain reactions multiply the score (combo x2, x3…).
- **Clock:** you start with 5:00. Every disk you clear adds time: 2 seconds per disk at first, halving every minute of play (never below 0.1s). The clock can't go above 5:00. The game ends when it hits 0.
- **Scoring:** 10 points per disk (orange 12, teal 15), plus 30 per extra disk in runs of 4 or 5, all multiplied by the combo.

### Unlocks

| Score | Unlock | How to make it | What it does |
|------:|--------|----------------|--------------|
| 2,000 | 5¼" disk | Four of a colour in a 2×2 square | Fills the square. Make a match next to it and it **head crashes**, wiping the 4×4 block around it (+10s). Too big to swap. |
| 3,000 | Orange disks | — | A seventh colour, worth 12 points. |
| 4,000 | USB stick | A **T**: a line of 3+ with one more disk of its colour touching a middle disk | Match it and it **wipes its whole row** (horizontal match) **or column** (vertical match). |
| 5,000 | Hard disk | Five or more in a line | Match it and it **formats** every disk of its colour (+10s). |
| 6,000 | Teal disks | — | An eighth colour, worth 15 points. |

**Combos:** drag any two special pieces onto each other to set both off. A USB stick set off this way wipes its row *and* column. Specials caught in another special's blast go off too.

If the board runs out of moves it reshuffles (removing any specials). Sit idle for 8 seconds and a possible move wiggles as a hint.

### Options

- **Scribbles / Names / Blank** change the disk labels (hand-scribbled lines, retro disk names like `DELUXE PAINT` and `DISK 2 OF 4`, or plain).
- **Sound on / Sound off** turns the sound effects on or off.
- Your best score, label style and sound setting are saved in the browser's `localStorage`.

## Sound

Every sound effect is synthesised live with the Web Audio API, so there are no audio files. They mix real floppy-drive noises (head-step clicks, motor hum, a 5¼" drive reading, the FORMAT C: chatter) with chiptune bleeps:

| Event | Sound |
|-------|-------|
| Select / swap / no match | Click, slide, buzz |
| Disks landing | Soft thud (rate-limited) |
| Match | Pentatonic run that climbs with the combo |
| 5¼" disk / USB stick / hard disk made | Drive reading the disk / plug-in blip / spin-up |
| Head crash / USB wipe / format | Grinding scrape / laser sweep / head chatter |
| Two specials together | Boom under a crash and a wipe |
| Start / unlock / reshuffle | Drive boot / jingle / rattle |
| Under 30s / under 10s | Clock tick / sharper tick |
| Time's up / new best | Power-down / fanfare |

The effects live in the `SFX` object in `index.html`.

## Tuning

The main difficulty knobs are constants near the top of the script in `index.html`:

| Constant | Default | Meaning |
|----------|---------|---------|
| `START_TIME` | `300` | Starting (and maximum) clock, seconds |
| `BONUS` | `2` | Seconds added per disk at the start |
| `HALF_LIFE` | `60` | Seconds of play for the per-disk bonus to halve |
| `MIN_BONUS` | `0.1` | Floor for the per-disk bonus |
| `SQUARES_AT` / `USB_AT` / `HDD_AT` | `2000` / `4000` / `5000` | Unlock scores for specials |
| `UNLOCKS` | orange 3000, teal 6000 | Extra colours |
| `VALUES` | 10 … 12, 15 | Points per disk by colour |

## Files

| File | Purpose |
|------|---------|
| `index.html` | The game: HTML, CSS and JavaScript in one file |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT licence |

## Licence

MIT, see [LICENSE](LICENSE).
