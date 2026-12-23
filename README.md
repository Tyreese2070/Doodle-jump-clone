# Jumping Man: a Doodle Jump clone

An endless vertical platformer written in Python with Pygame. Bounce from platform to platform, collect power-ups and climb as far as you can. Made for my A-Level Computer Science project.

![Gameplay](images/gameplay.gif)

## Features

- Randomly placed platforms that scroll as you climb
- Edges that wrap around, so leaving one side brings you back on the other
- Three pickups: apples, jump boost and forcefield
- A top 10 leaderboard saved between games
- Pause menu, options menu and sound effects

## Run it

You need Python 3 and Pygame. I recommend Python 3.12, which this was last tested with (Pygame 2.6.1).

```bash
git clone https://github.com/Tyreese2070/Doodle-jump-clone.git
cd "Doodle-jump-clone/Computing Coursework - Finished"
pip install pygame
python main.py
```

Run it from inside that folder, because the game loads its images and sounds from `Assets` next to it.

## Controls

| Key | Action |
|---|---|
| A / D or Left / Right | Move |
| Esc | Pause, or go back in a menu |
| B | Resume from pause |
| P, L, O, Q | Play, leaderboard, options, quit (main menu) |
| L, R, M | Add score to leaderboard, restart, main menu (game over) |

To save a score, press L, type a name of up to 10 letters or numbers, then press Enter.

## Pickups

Each new platform has a 1 in 10 chance of carrying one.

| Pickup | Effect |
|---|---|
| Apple | Adds 10 to your final score |
| Jump boost | Makes your next bounce much higher |
| Forcefield | Saves you from one fall, for up to 10 seconds |

Your score is the distance climbed, plus the seconds survived, plus 10 for each apple.

## Files

Everything is in `Computing Coursework - Finished`:

| File | Purpose |
|---|---|
| `main.py` | The game |
| `Assets/` | Sprites and sounds |
| `leaderboard.txt` | Saved scores, in Python's pickle format |
| `fix leaderboard.py` | Replaces the leaderboard with ten blank entries |
| `Computing Project Documentation (1).docx` | The project write-up |

## Known issues

- Menu text is misaligned on some screens:

  <img src="images/menu.png" alt="Main menu with overlapping button text" width="250">

## Licence

All rights reserved. The code is public to view, not open source. See [LICENSE](LICENSE).
