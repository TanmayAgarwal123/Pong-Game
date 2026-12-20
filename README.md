# Pong Game

Two-player Pong on one keyboard, built with Python's `turtle` module.

## Controls

| Player | Up | Down |
|---|---|---|
| Left paddle | `W` | `S` |
| Right paddle | Up arrow | Down arrow |

## Rules

- The ball bounces off the top and bottom walls and off the paddles.
- Miss the ball and your opponent scores a point; the ball returns to the centre and is served the other way after a one-second pause.

## How it is built

| File | Role |
|---|---|
| `main.py` | Creates the screen, the two paddles, the ball and the scoreboard, binds the keys, and runs the game loop |
| `paddle.py` | `Paddle` class (a `Turtle`): created at a given position, with `go_up()` and `go_down()` |
| `ball.py` | `Ball` class: `move()`, `bounce_y()` for walls, `bounce_x()` for paddles, and `reset_position()` after a point |
| `scoreboard.py` | `Scoreboard` class: draws both scores, `l_point()` and `r_point()` |

Collision detection: the ball bounces off a wall when its y position passes ±280, and off a paddle when it is within 50 px of the paddle and past x = ±320. A ball that passes x = ±380 counts as a miss.

## Run it

```bash
git clone https://github.com/TanmayAgarwal123/Pong-Game.git
cd Pong-Game
python main.py
```

Needs Python 3 with Tk support. No third-party packages.

## License

See [LICENSE](LICENSE).
