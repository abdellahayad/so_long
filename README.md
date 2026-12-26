# so_long

A small 2D game in C using the MiniLibX graphics library, built as part of the 42 curriculum at 1337. The player collects every item on the map, then reaches the exit.

![so_long gameplay](docs/demo.gif)

*Collecting every key, then reaching the exit on maps/map.ber*

## Features

- Map loading from `.ber` files
- Map validation, including a flood fill that checks the level can be completed
- On-screen move counter

## Build

Requires macOS with MiniLibX installed.

```sh
cc so_long.c flood_fill.c get_next_line.c help_to_move.c int_to_str.c move_player.c \
   parssing_map.c procces_imag.c split.c utils.c utils_2.c \
   -lmlx -framework OpenGL -framework AppKit -o so_long
```

## Usage

```sh
./so_long maps/map2.ber
```

| Key | Action |
| --- | --- |
| Arrow keys | Move |
| `Esc` | Quit |

## Map format

| Character | Meaning |
| --- | --- |
| `1` | Wall |
| `0` | Empty space |
| `P` | Player start |
| `C` | Collectible |
| `E` | Exit |
