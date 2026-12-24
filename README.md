<div align="center">

[![Neon Ascent title screen](docs/images/title.png)](https://milex84.github.io/neon-ascent/)

# Neon Ascent

**A fast tower jumper in a rainy cyberpunk megacity.**<br>
Build speed, bounce off the walls and chain jumps up an endless tower.

### [▶ Play in your browser](https://milex84.github.io/neon-ascent/)

No install, no account.

</div>

![Gameplay: a runner chains jumps from Rust Row into Night Market](docs/images/gameplay.gif)

## How to play

- **Speed is height.** The faster you run, the higher you jump.
- **Use the walls.** They bounce you back at almost full speed.
- **Chain combos.** Skip two or more floors per jump to keep a combo alive.
- **Keep climbing.** The screen scrolls up and gets faster. Fall off the bottom and the run is over.

| Platform | What it does |
|---|---|
| Orange | Breaks shortly after you land |
| Yellow arrows | Launches you upwards |
| Moving | Carries you along with it |

## Controls

| Action | Keyboard | Gamepad | Touch |
|---|---|---|---|
| Run | <kbd>←</kbd> <kbd>→</kbd> or <kbd>A</kbd> <kbd>D</kbd> | Left stick or D-pad | On-screen arrows |
| Jump | <kbd>Space</kbd> or <kbd>↑</kbd> | A, B or X | Right half of the screen |
| Pause | <kbd>P</kbd> or <kbd>Esc</kbd> | Start | Pause button |

Hold jump to keep jumping. You can change the keyboard keys under **Controls** in the menu.

## Scoring

| Source | Points |
|---|---|
| Each floor climbed | 10 |
| Each data chip | 25 |
| A combo of two or more jumps | Floors in the combo, squared |

A 20-floor combo pays 400 points. A 60-floor combo pays 3,600.

The top eight scores per difficulty are saved in your own browser. There is no online leaderboard.

## Difficulties

| Level | What to expect |
|---|---|
| **Rookie** | Wide ledges, slow climb |
| **Runner** | The intended rush |
| **Chrome** | Narrow, moving and breaking ledges |
| **Flatline** | You will fall. How high first? |

## Zones

| | |
|:---:|:---:|
| ![Rust Row](docs/images/rust-row.png)<br>**Rust Row** | ![Night Market](docs/images/night-market.png)<br>**Night Market** |
| ![Corp Heights](docs/images/corp-heights.png)<br>**Corp Heights** | ![Acid Gardens](docs/images/acid-gardens.png)<br>**Acid Gardens** |
| ![Orbital Dock](docs/images/orbital-dock.png)<br>**Orbital Dock** | ![Dead Signal](docs/images/dead-signal.png)<br>**Dead Signal** |

## Also in the game

- Three runners: Kaze, Nova and Bit-7
- Synthwave music and sound effects, generated live in the browser
- Switches for the CRT lines and for the screen shake and glitch effects

## Run it locally

Download [`index.html`](index.html) and open it. The whole game is that one file, with no libraries and no build step.
