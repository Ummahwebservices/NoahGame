# NoahGame

Browser games, each in a single HTML file. To play one, download the file and open it in Chrome, Edge, Safari or Firefox.

| Game | File |
| --- | --- |
| Space Shooter | [`index.html`](index.html) |
| Robot Rescue 3D | [`robot-rescue-3d/index.html`](robot-rescue-3d/index.html) |

## Robot Rescue 3D

A 3D action platformer with 30 levels in 7 worlds. Each world ends with a giant boss, on levels 4, 9, 14, 19, 24, 29 and 30. The last one, Titan Bot, is taller than the buildings around it.

- **Normal levels:** defeat every enemy, then reach the right edge.
- **Boss levels:** defeat the boss and free every caged robot.

The game plays offline. Three.js 0.170.0 (MIT License) is built into the file, and every model, texture and sound is generated in code.

### Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Move | Left/Right or A/D | Stick or d-pad |
| Jump | Up, W or Space | A |
| Attack | Z, J or X | X, Y or RT |
| Dash (unlocks after Level 4) | Shift, C or K | B, RB or LT |
| Pause | Esc or P | Start |
| Start, continue or skip the intro | Enter | |
| Mute | M | |

On phones and tablets, touch buttons appear on screen.

To start at a given level, add `?level=N` (1 to 30) to the end of the address in the browser bar. For example, `?level=30` goes straight to Titan Bot.
