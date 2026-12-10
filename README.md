<p align="center">
  <img src="assets/banner.svg" alt="Chunky Fish banner" width="700">
</p>

<p align="center">
  <a href="https://henner4746.github.io/chunky-fish/"><img alt="Play in browser" src="https://img.shields.io/badge/play%20in%20browser-ffd166?style=for-the-badge&labelColor=3b2a10"></a>
  <img alt="Single file" src="https://img.shields.io/badge/single%20file-HTML-4ec0ca?style=for-the-badge&labelColor=3b2a10">
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-0-ef476f?style=for-the-badge&labelColor=3b2a10">
</p>

<p align="center">
  <img src="screenshot.png" alt="Chunky Fish gameplay" width="200">
</p>

A chubby-fish take on the classic tap-to-flap arcade game. Flap through the pipes, keep your chunky fish alive, and chase your best score.

**Play it now:** https://henner4746.github.io/chunky-fish/

## Play

Open the link above, or open `index.html` locally. Nothing to install.

| Input | Action |
| --- | --- |
| Click / tap | Flap |
| Space / Arrow Up | Flap |
| Click / tap after game over | Restart |

## Features

- A thick, expressive fish with a wiggling, dripping mouth
- Fixed 60 Hz physics, so the game plays the same on 60, 120 and 144 Hz screens and on phones
- Responsive canvas that scales to any screen size
- Best score saved in the browser (localStorage)
- Screen shake and feather and splash particles
- One file, no build step, no dependencies

## Tuning

All the important numbers sit at the top of the script:

| Constant | What it does |
| --- | --- |
| `GRAVITY` | How fast the fish falls |
| `FLAP` | How strong each flap is |
| `PIPE_GAP` | Size of the gap between pipes |
| `PIPE_SPEED` | How fast the pipes scroll |
| `PIPE_INTERVAL` | Time between new pipes (ms) |

## Project layout

```
chunky-fish/
├── index.html        # the whole game
├── screenshot.png    # gameplay screenshot
└── assets/banner.svg # README banner
```

## Credits and license

All code and artwork in this repository are original. This project is not affiliated with, endorsed by, or connected to the makers of Flappy Bird.
