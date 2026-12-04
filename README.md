# Retro Platformer

A 2D side-scrolling platformer written in Python with the Arcade library: five levels, each a
little harder than the last. Collect coins, avoid the patrolling slimes and reach the green flag.
You have 3 lives.

## Controls

| Key | Action |
|---|---|
| Left / Right arrow | Move |
| Up arrow | Jump |

When the game is over, click **Restart** or press **R**; press **Q** to quit.

## Run it

Python 3.10 or newer.

```
pip install -r requirements.txt
python main_phase1.py
```

## How it is built

| File | What it does |
|---|---|
| `main_phase1.py` | Starts the game |
| `mario_game.py` | The game window: builds each level, moves the camera with the player, handles collisions, score and the restart button |
| `player.py` | Player movement and jumping |
| `enemy.py` | Slimes that walk back and forth between two points |
| `coin.py` | Coins |
| `game_platform.py` | Platform blocks |
| `game_state.py` | Level, lives and score |
| `constants.py` | Screen size, gravity, jump and move speed |

Graphics are Arcade's built-in sprites.
