<p align="center"><img src="docs/img/title.png" width="640" alt="The title screen of JagSwarm"></p>

# JagSwarm

A space shooter for the **Atari Jaguar**, in the manner of the arcade games of the early 1980s, with its own pictures, sounds and music.

**Download:** [JagSwarm 1.0](https://github.com/dowdle/jagswarm/releases/tag/v1.0)

- Waves of bugs that fly in, form up and attack
- A queen can catch your ship with her beam. Shoot her while she attacks to win it back: then you fly two.
- Bosses, bonus stages and power-ups: rapid fire, wide fire, a shield, an extra ship

| | |
|---|---|
| ![A wave flies in](docs/img/wave.png) | ![A boss](docs/img/boss.png) |
| ![A bonus stage](docs/img/bonus.png) | |

It is also one of the three games in [OverDrive](https://github.com/dowdle/overdrive).

## Play it

Download [`release/jagswarm-1.0.j64`](release/jagswarm-1.0.j64), a cartridge image of 2 MB, and use it with

- a real Jaguar and a flash cartridge such as the GameDrive,
- a MiSTer with the Jaguar core, or
- an emulator.

| | |
|---|---|
| D-pad | fly |
| B (or A, C) | fire |
| Pause | break |
| 6 | music on and off |
| \* and # together | title screen |

## Build it

You need Python 3 with Pillow and NumPy, and Budfolk's Jaguar tools (<https://atari-jaguar.com/>), unpacked to `sdk/jaguar-tools`, or anywhere
else with the variable `JAGTOOLS` pointing there. The font paths in the scripts are those of Fedora. Then:

    python3 jagswarm/build.py        # makes jagswarm/build/jagswarm.j64

| Folder | |
|---|---|
| `jagswarm/` | the game: `game.c` has the rules, `main.c` the screen, sounds and controller, `themes/bugs.py` the look |
| `overdrive/` | the files shared with [OverDrive](https://github.com/dowdle/overdrive), for saving |

## Thanks

**Budfolk** for the Jaguar compilers, linker and emulator

## How it was made

In December 2026, as a conversation between a person and an AI. **Scott Dowdle** had the ideas, decided on features and look, and play-tested.
**Claude**, an AI by Anthropic, did the programming, pictures, sounds and automatic tests.

## License

GNU General Public License, version 2 or (at your option) any later version; see [COPYING](COPYING). No warranty. This is an unofficial hobby
project, not made, licensed or endorsed by Atari. Atari and Jaguar are trademarks of their owner.
