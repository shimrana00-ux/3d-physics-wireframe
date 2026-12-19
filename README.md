# 3D Physics Wireframe Engine

Pseudo-3D wireframe cubes with gravity, tumbling rotation, and bouncing — all in one HTML file, no libraries. The 3D is done by hand: each cube's corners get rotated on three axes and projected onto a 2D canvas, with a perspective floor grid and soft shadows to sell the depth.

Play: https://shimrana00-ux.github.io/3d-physics-wireframe/

![3D Physics Wireframe Engine demo](demo.svg)

## How to play

- **Click** anywhere to drop a cube
- **Drag and release** to throw one (a dashed line shows your throw)
- **Cube rain** drops 22 cubes from the top
- **Shake** launches everything already on screen
- **Space** pauses, **C** clears

## Controls

- **Gravity** — from floaty moon physics to heavy drops
- **Bounciness** — how much energy cubes keep when they hit the floor, walls, or each other
- **Cube size** — size of newly spawned cubes

Cubes collide with each other, pick up spin when they bounce, and settle with floor friction. The pile caps at 140 cubes so it stays smooth.

## Running it locally

Open `index.html` in any browser. That's it — no build step, no dependencies.

Built by Shimran Alam.
