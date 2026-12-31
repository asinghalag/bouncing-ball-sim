# 2D Bouncing Ball Simulation

A Pygame-based visual experiment in discrete motion and boundary collisions. Balls accelerate under a constant downward acceleration, reflect at the boundary and may duplicate when returning to a central region.

## Simulation behavior

- Per-frame position and velocity updates with downward acceleration.
- Rectangular or circular boundary modes.
- Circular reflection calculated from the surface normal.
- Duplication gated by a prior wall collision and a one-second cooldown.
- Interactive backgrounds and simulation reset.

## Run locally

```bash
python -m pip install -r requirements.txt
python bouncy_ball.py
```

| Key | Action |
| --- | --- |
| C | Circular boundary |
| S | Rectangular boundary |
| B | Black background |
| O | Orange gradient |
| L | Blue gradient |
| R | Reset to one ball |

## Model limitations

The dynamics use frame-based time steps. The simulation handles wall reflections without inter-ball contact, rotational motion or energy accounting during duplication. It is an exploratory visualization, not a validated rigid-body solver.

Potential extensions include fixed time steps, restitution, ball-to-ball collisions, energy diagnostics and a configurable particle limit.
