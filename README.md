# Pixel Runner

A small side-scrolling runner built with Pygame. Jump to avoid snails and flies, survive as long as possible, and beat the timer-based score.

## Features
- Sprite-based architecture (Player and Obstacle classes)
- Smooth animations for walking, jumping, and enemy frames
- Timer-based obstacle spawning and score tracking
- Simple collision handling and restart flow
- Background music and jump sound

## Requirements
- Python 3.8+
- Pygame

Install dependencies:
```bash
pip install pygame
```

## Project Structure (expected assets)
- graphics/
  - Sky.png
  - ground.png
  - Player/
    - player_walk_1.png
    - player_walk_2.png
    - jump.png
    - player_stand.png
  - Fly/
    - Fly1.png
    - Fly2.png
  - snail/
    - snail1.png
    - snail2.png
- audio/
  - music.wav
  - jump.mp3
- font/
  - Pixeltype.ttf
- main.py (the game script)

Adjust paths if assets are in different locations.

## Run
```bash
python main.py
```

## How to Play
- Press SPACE on the intro screen to start.
- Press and hold/repeat SPACE to jump (only when on the ground).
- Avoid obstacles (snails on ground, flies in air).
- Game ends on collision; press SPACE to play again.
- Score equals elapsed survival time.

## Notes
- The game window is 800x400 at 60 FPS.
- Background music loops; jump sound volume is preset to 0.5.
- Obstacles spawn every 1.5 seconds with weighted randomness.

## Recommended .gitignore
```gitignore
# Virtual environments
.venv/
venv/
env/
.env/

# Python
__pycache__/
*.py[cod]
*.egg-info/
build/
dist/

# Pygame cache/tools
.pytest_cache/
.mypy_cache/
```
