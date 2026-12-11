# cub3D

A ray-casting engine inspired by **Wolfenstein 3D**, written in C for the 42
curriculum. It renders a textured, first-person 3D view from a 2D map using
DDA ray casting, powered by **MiniLibX**.

```console
$ ./cub3d mandatory/maps/map.cub
```

## Features

### Mandatory
- **Ray casting** — one ray per screen column with the DDA algorithm
- **Textured walls** — north / south / east / west XPM textures, correctly
  stretched and sampled
- **Flat floor & ceiling** — solid colors parsed from the map file
- **Window management** — 1024×768 window, clean close on `Esc` or the close button
- **Movement** — `W` `A` `S` `D` to move/strafe, `←` `→` to rotate
- **Collision detection** — the player can never walk through walls
- **Map validation** — rejects unclosed maps, missing/invalid textures, bad
  RGB values, misplaced players, and leaks between walls
- **Error reporting** — precise messages with a non-zero exit status

### Bonus
- **Live minimap** — 20×20 tile overview with walls, doors, and the player marker
- **Doors** — `D` tiles that open and close with `F`, blocking the player while shut
- **Mouse look** — move the mouse to turn the camera
- **Weapon key** — `E` toggles the weapon state

## Requirements

- **macOS** (the Makefile links `-framework OpenGL -framework AppKit` and uses
  macOS keycodes)
- `cc`, `make`
- **MiniLibX** (`libmlx`) installed so `-lmlx` resolves — the 42 clone or the
  [official repo](https://github.com/42Paris/minilibx-macOS)

## Build

```sh
make          # build the mandatory binary: ./cub3d
make bonus    # build the bonus binary:    ./cub3d_bonus
make clean    # remove object files
make fclean   # remove object files and binaries
make re       # full rebuild
```

Compiled with `-Wall -Wextra -Werror`, and each part bundles its own copy of
`libft`.

## Run

```sh
./cub3d mandatory/maps/map.cub    # mandatory
./cub3d_bonus bonus/maps/map.cub  # bonus
```

### Controls

| Key | Action |
| --- | --- |
| `W` / `S` | Move forward / backward |
| `A` / `D` | Strafe left / right |
| `←` / `→` | Rotate the camera |
| Mouse | Rotate the camera (bonus) |
| `F` | Open or close a nearby door (bonus) |
| `E` | Weapon key (bonus) |
| `Esc` | Quit |

## Map format (`.cub`)

```text
NO mandatory/textures/wall_north.xpm
SO mandatory/textures/wall_south.xpm
WE mandatory/textures/wall_west.xpm
EA mandatory/textures/wall_east.xpm

F 110,110,100
C 0,0,0

111111
100001
100001
10N001
100001
111111
```

| Element | Meaning |
| --- | --- |
| `NO` `SO` `WE` `EA` | Path to the wall texture for each cardinal direction (`.xpm` only) |
| `F` / `C` | Floor and ceiling color as `R,G,B` (0–255) |
| `1` | Wall |
| `0` | Empty space |
| `N` `S` `E` `W` | Player spawn position and facing direction (exactly one) |
| `D` | Door (bonus) |

The map must be fully enclosed by walls, with no gaps between wall segments.

## Project layout

```
.
├── Makefile              # builds both mandatory and bonus
├── mandatory/
│   ├── includes/cub3d.h  # types, keycodes, prototypes
│   ├── src/main.c        # argument check, hooks, MLX loop
│   ├── parsing/          # .cub reader, map & header validation
│   ├── raycaster/        # DDA, wall drawing, input, game loop
│   ├── libft/            # bundled C standard library
│   ├── maps/             # sample maps
│   └── textures/         # wall XPM textures
└── bonus/                # same structure + minimap, doors, mouse look
```

### How a frame is drawn

1. Read the key state and update the player position (with collision checks).
2. For each screen column, cast a ray and run **DDA** until it hits a wall.
3. Compute the perpendicular wall distance → wall height on screen.
4. Pick the texture from the hit face, sample the column, and draw the stripe.
5. Paint floor and ceiling, then overlay the minimap (bonus).

## Authors

- **Hamza Falati** ([@Hamza-fl](https://github.com/Hamza-fl))
- **Abderrahmane Sebban** ([@abdo-sebban](https://github.com/abdo-sebban))
