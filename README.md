# 6ixth Sense's Subliminal Studio

Free tools for making real subliminals on your own machine. No accounts, no cloud, no data collection. Your scripts and your audio never leave your computer.

**[Download the latest installer from the Releases page](../../releases/latest)**

One installer, two apps that work together. Both are Windows apps. They install per user, no admin rights needed, and uninstalling never touches the scripts you wrote.

---

## Subliminal Studio

![The 3D view during playback, 254 voices moving around the listener](screenshots/studio-3d-view.png)

![The Render menu, with ultrasonic and masked output](screenshots/studio-render-menu.png)

Builds the audio: your affirmations, spoken in shifting voices, placed in a huge 3D space around the listener and rendered to a single file you keep forever.

- Binaural 3D placement using a full sphere dummy head dataset, so voices sit at real positions around you, above and below included
- Movement per voice: orbit around the listener, proximity in meters, orbit speed
- Named placements, including forebrain above the listener and prefrontal cortex in front
- Distance you control: edge loudness, near cap level, near cap distance, and an air absorption filter that dulls a voice as it moves away
- Doppler pitch shift from movement, switchable
- Normal affirmations and meta affirmations in separate panels. Meta always fills the length of the scripts, so nothing front loads
- Masked output, sitting under a masking track at a volume you set
- Ultrasonic output with a carrier you choose, 17000 to 18000 Hz recommended
- Pitch shifting in semitones, and per file variants so repeats are not identical
- Output format, sample rate and bit depth, or keep the source rate
- CPU usage from balanced to every core. NVIDIA cards are used automatically, everything else falls back to the normal path
- Long renders checkpoint to disk and resume where they stopped instead of dying
- Presets you can save, load and delete

---

## Subliminal Flasher

![The Flasher with both decks loaded and running](screenshots/flasher.png)

Flashes your written scripts on screen, with the timing, repetition and placement under your control.

- Two decks: a regular script on channel A, a meta script on channel B, both driven by one transport
- Four display modes, letter, word, line and paragraph, each with its own size and its own pause
- Flash duration and interval down to 8 ms, opacity, color, font, and which monitor it runs on
- Repetitions and runs, loop, random position, scatter
- A script library with cards, sorting, and ratings for short, medium and long term, because a line can look perfect in week one and be unlivable by month three
- Editors that open in front and remember their size, notes windows, undo and redo, find and replace, prefix and suffix across every line
- Spell check in English, Spanish, Portuguese and Russian
- Text inside « » organizes the file and never flashes
- Your session comes back as you left it, both decks still loaded
- Create and edit while it is playing

---

## Installing

1. Download the setup file from [Releases](../../releases/latest).
2. Run it. Windows SmartScreen may warn you because this is a free unsigned app: click "More info", then "Run anyway". That warning is about the missing paid certificate, not about what the app does.
3. Find both apps in the Start Menu under "6ixth Sense".

## Script files

Scripts and programs are single files, and they are yours to keep, edit and trade: send one to a friend, they double click it and it opens in their Flasher with your settings intact.

- `.sub6s` a script, loads on deck A
- `.sub6m` a meta script, loads on deck B
- `.sub6p` a program, loads both decks at once

Older `.sub6` files still open, and they upgrade to the new extension the next time you save them.

The installer comes with one free sample script and one free sample meta script, already loaded on both decks the first time you open the Flasher. They ship locked so you cannot change them by accident; unlock them and do as you like. Corrected versions of those two, and anything else people share, live in [scripts](scripts) and [prompts](prompts).

## Why free?

Because the tools for working on your own mind should not be rented to you. The full story is on the intro screen of the Studio. If it helps you and you want to support the work, there is a donation option inside the app, or directly at [ko-fi.com/6ixthsense](https://ko-fi.com/6ixthsense). Donors unlock a few extras inside the apps.

## What this repository is not

The application source code is not published here. This is the home for the downloads, shared scripts and prompt collections.
