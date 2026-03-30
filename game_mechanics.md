# Game Mechanics

## Physics

### Gravity
The bird is constantly pulled downward by gravity. Each frame, the bird's velocity increases by a gravity constant.

### Flap
Clicking or pressing Space applies an upward velocity impulse, counteracting gravity.

### Velocity

```
velocity += gravity       // each frame
bird.y += velocity        // apply velocity
```

On flap: `velocity = -flapStrength`

## Pipes

- Pipes spawn at regular intervals off the right edge of the screen
- Each pipe pair has a randomized gap position
- Pipes scroll left at a constant speed
- Pipes are removed when they exit the left edge

## Collision Detection

The game checks for:
- Bird hitting the **top or bottom pipe** of any pair
- Bird hitting the **ground**
- Bird going above the **ceiling**

## Scoring

- Score increments by 1 when the bird's x-position passes a pipe pair's x-position
- Best score is tracked in memory for the session

## Game States

1. **Start** — Waiting for first click
2. **Playing** — Active gameplay
3. **Game Over** — Collision detected, shows score and restart option
