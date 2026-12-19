# Asteroid

A minimal Asteroids-style arcade game written in Python with [Pygame](https://www.pygame.org/). Pilot a triangular ship in the middle of the screen, shoot incoming asteroids, and survive as long as you can. Touch an asteroid and it's game over.

## Features

- Ship you can rotate, thrust forwards and backwards, and fire from
- Asteroids spawn continuously from random screen edges, in three sizes
- Shot asteroids split into two smaller, faster ones until they reach the minimum size
- Circle-based collision detection for ship, asteroids and shots
- Frame-rate independent movement (capped at 60 FPS)

## Requirements

- Python 3 (a version supported by pygame 2.6.1)
- pygame 2.6.1 (pinned in `requirements.txt`)

## Getting started

```bash
# 1. Clone the repository and enter it
git clone https://github.com/vishwain/asteroid.git
cd asteroid

# 2. (Recommended) create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the game
python main.py
```

## Controls

| Key     | Action                      |
| ------- | --------------------------- |
| `A`     | Rotate left                 |
| `D`     | Rotate right                |
| `W`     | Move forward                |
| `S`     | Move backward               |
| `Space` | Shoot (hold to auto-fire)   |

Close the window to quit.

## How it plays

- The ship starts in the centre of a 1280x720 window.
- Asteroids drift in from a random edge roughly every 0.8 seconds, with a random size (radius 20, 40 or 60) and speed.
- Hitting an asteroid with a shot destroys it. Any asteroid larger than the smallest size splits into two, each one size smaller and 20% faster, flying off at slightly different angles.
- If an asteroid touches the ship, "Game over!" is printed to the console and the game exits.
- Firing has a 0.3 second cooldown.

## Project structure

| File               | Description                                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------- |
| `main.py`          | Entry point. Sets up Pygame, the sprite groups and the game loop, and handles collisions.      |
| `circleshape.py`   | `CircleShape` base class (position, velocity, radius, circle collision) for all game objects.  |
| `player.py`        | `Player` ship: drawing, rotation, movement, input handling and shooting.                       |
| `asteroid.py`      | `Asteroid`: drawing, movement and splitting into smaller asteroids.                            |
| `asteroidfield.py` | `AsteroidField`: spawns asteroids at random edges on a timer.                                  |
| `shot.py`          | `Shot`: the projectiles fired by the player.                                                   |
| `constants.py`     | Tunable values such as screen size, speeds, radii, spawn rate and cooldowns.                   |
| `requirements.txt` | Python dependencies.                                                                           |

### How it fits together

Every game object inherits from `CircleShape`, which extends `pygame.sprite.Sprite`. `main.py` creates the `updatable`, `drawable`, `asteroids` and `shots` sprite groups and assigns them as each class's `containers`, so a new sprite is registered in the right groups automatically when it is created. Each frame the loop draws everything, updates everything with the elapsed time (`dt`), then checks asteroid-vs-ship and asteroid-vs-shot collisions.

## Configuration

Gameplay is tuned through `constants.py`:

| Constant                 | Default | Meaning                                         |
| ------------------------ | ------- | ----------------------------------------------- |
| `SCREEN_WIDTH` / `SCREEN_HEIGHT` | 1280 / 720 | Window size in pixels                  |
| `PLAYER_RADIUS`          | 20      | Ship size                                       |
| `PLAYER_SPEED`           | 200     | Ship movement speed                             |
| `PLAYER_TURN_SPEED`      | 300     | Ship rotation speed (degrees per second)        |
| `PLAYER_SHOOT_SPEED`     | 500     | Speed of fired shots                            |
| `PLAYER_SHOOT_COOLDOWN`  | 0.3     | Seconds between shots                           |
| `SHOT_RADIUS`            | 5       | Shot size                                       |
| `ASTEROID_MIN_RADIUS`    | 20      | Smallest asteroid size                          |
| `ASTEROID_KINDS`         | 3       | Number of asteroid sizes (max radius = min x kinds) |
| `ASTEROID_SPAWN_RATE`    | 0.8     | Seconds between asteroid spawns                 |

## Ideas for future work

- Score, lives and a proper game-over screen
- Screen wrap-around for the ship
- Sound effects and nicer visuals
