# Fighting Pixel Man

A turn-based terminal game in Python. Choose Water, Fire, or Earth and battle a computer opponent with five moves. Each round renders both characters side by side and shows their health and energy.

## Run locally

Requires Python 3 and a UTF-8 terminal. The game has no third-party dependencies.

```sh
git clone https://github.com/wexu0235/fighting_pixel_man.git
cd fighting_pixel_man
python main.py
```

Enter a name and choose an element. From the main menu, enter `1` to start a battle, `2` to see the current session’s win/loss/draw record, `3` for help, or `4` to quit.

## Battle rules

Both fighters start with 10 health and 10 energy. Energy recovers by 1 after each round, up to 10. Water beats Fire, Fire beats Earth, and Earth beats Water.

| Key | Move | Energy | Effect |
| --- | --- | ---: | --- |
| `1` | Normal attack | 0 | Deal 1 damage. |
| `2` | Element attack | 2 | Deal 2 damage with elemental advantage, otherwise 1. |
| `3` | Special attack | 5 | Deal 4 damage. |
| `4` | Defend | 2 | Block 1 damage, or 2 against an element that counters yours. |
| `5` | Reflect | 3 | Return incoming damage to the opponent. |

A battle ends when either fighter reaches zero health. If both reach zero in the same round, the battle ends in a draw. Results are kept for the current session.

## Source files

- [`main.py`](main.py) handles the terminal menu and battle setup.
- [`game.py`](game.py) resolves each round and chooses the opponent’s move.
- [`player.py`](player.py) tracks moves, health, energy, and session results.
- [`ascii.py`](ascii.py) contains character art and side-by-side rendering.
