# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## 1.0.0 - 2026-12-10

### Added
- Sound effects for every game event, synthesised with the Web Audio API (no audio files): select, swap, no match, landing, matches that climb with the combo, each special being made and set off, Double trouble, start, unlocks, reshuffle, a clock tick under 30 seconds and a sharper one under 10, Time's up and a new-best fanfare.
- The 5¼" disk sound is a drive reading it: door latch, motor hum and bursts of head steps.
- **Sound on / Sound off** button in the score bar, saved in `localStorage`.
- Playable online with GitHub Pages.

## 0.8.0 - 2026-12-09

### Added
- Drag any two special pieces (5¼" disk, USB stick, hard disk) onto each other to set both off. A USB stick set off this way wipes its row and column.
- Specials caught in another special's blast now go off too, so they chain.

## 0.7.0 - 2026-12-09

### Added
- Hard disks, unlocked at 5,000 points: five or more in a line turns the middle disk into a hard disk. Matching it formats every disk of its colour (+10s, 50 point bonus).

### Changed
- 5¼" disks now **head crash** when triggered, wiping the 4×4 block around them, instead of formatting their colour.

## 0.6.1 - 2026-12-09

### Changed
- A T shape now only needs a one-disk tail on the middle of a line of three, making USB sticks far more common.

## 0.6.0 - 2026-12-09

### Added
- USB sticks, unlocked at 4,000 points: T and + shaped matches turn the crossing disk into a USB stick that wipes its row or column when matched.

## 0.5.1 - 2026-12-09

### Changed
- The 2×2 square match (5¼" disks) now unlocks at 2,000 points.

## 0.5.0 - 2026-12-09

### Added
- 5¼" disks: four of a colour in a 2×2 square merge into one big disk. A match next to it formats every disk of its colour (+10s). Big disks fall as a block and can't be swapped.

## 0.4.0 - 2026-12-09

### Added
- Orange disks join at 3,000 points and teal at 6,000, with a banner when each arrives.
- Orange disks are worth 12 points and teal 15 (others 10).

## 0.3.1 - 2026-12-09

### Changed
- Harder: the per-disk time bonus halves every 60 seconds (was 90) with a 0.1s floor, and the clock is capped at 5:00.

## 0.3.0 - 2026-12-09

### Changed
- The per-disk time bonus now shrinks as the game goes on, shown as "Per disk" in the HUD.

## 0.2.0 - 2026-12-09

### Added
- Timed mode: 5 minutes on the clock, +2 seconds per disk cleared, red under 30 seconds.
- Start screen using the Falling Floppies stacking animation, with rules, best score and last score.
- "Time's up!" ending with the disks falling off the board, and a Quit button.

### Removed
- Moves counter (replaced by the clock).

## 0.1.0 - 2026-12-09

### Added
- First draft: 8×8 match-three board of upright 3.5" floppy disks in six colours, built from the Falling Floppies disk drawings.
- Tap-tap or drag to swap, cascades with combo multiplier, score and best score, idle hint, automatic reshuffle when no moves remain.
- Scribbles / Names / Blank label styles.

