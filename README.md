# ASCII Eyes

Turns a video into a live ASCII animation using Python, OpenCV, NumPy, and pygame. The characters draw in at the start like a line-art reveal, then play the video frame by frame.

## Input video

The animation uses `her_eyes.mp4`, included in this project folder.

## Project structure

```
.
├── ascii_eyes.py
├── her_eyes.mp4
├── README.md
└── requirement.txt
```

## Setup

```bash
python -m pip install -r requirement.txt
```

## Run

Run this command from the project folder:

```bash
python ascii_eyes.py
```

Press **Esc** to close the window.

## Settings

Edit the block at the top of `ascii_eyes.py`:

| Setting | What it does |
|---|---|
| `VIDEO` | Path to the input video |
| `COLS` | ASCII characters per row (higher = more detail) |
| `FONT_SIZE` | Size of each character |
| `BG` / `INK` | Background and character colors |
| `INTRO` | Seconds for the draw-in effect |
| `RAMP` | Characters used, dark to bright |
| `HIDE_BLACKOUTS` | Holds the last frame during black flashes in the video |

## How it works

1. Finds and crops away the black bars around the video.
2. Shrinks each frame to a grid of `COLS` x rows and converts brightness to a character from `RAMP`.
3. Draws the grid with pygame, revealing each cell at a random moment during `INTRO`.
