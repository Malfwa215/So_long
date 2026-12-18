*This project has been created as part of the 42 curriculum by admoufle.*

# So_long

## Description

A small 2D game built on **MiniLibX**: a map is read from a file, rendered as
a tile grid, and played with the keyboard. The player collects every item, then
reaches the exit — and the program must refuse a map it cannot solve.

## Build

```sh
make
```

The `minilibx-linux.tgz` archive at the root is the graphical library as it was
distributed; the Makefile unpacks and builds it.

## Usage

```sh
./so_long maps/level1.ber
```

## What is implemented

- **map validation** — the file must be rectangular, closed by walls, contain
  exactly one player, one exit and at least one collectible; any violation stops
  the program with an explicit message.
- **rendering** — one texture per tile type, loaded once at start-up, drawn with
  `mlx_put_image_to_window`.
- **input** — keyboard hooks for movement, window close, and the escape key.
- **game loop** — collectibles counter, exit unlocking, move counter in the
  terminal.

## Notes

The graphical library is committed as an archive to keep the project
self-contained; in a modern setup it would be a system dependency.
