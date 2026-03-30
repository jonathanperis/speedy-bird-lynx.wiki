# Game Mechanics

## Game States

The game uses a simple state machine with three states:

| State | Value | Description |
|-------|-------|-------------|
| `getReady` | 0 | Title/ready screen. Bird idles, background is still. Click to begin. |
| `play` | 1 | Active gameplay. Bird responds to input, pipes scroll, score increments. |
| `gameOver` | 2 | Game over panel shows current and best score. Click to return to ready screen. |

State transitions:
```
getReady --[click/spacebar]--> play --[collision]--> gameOver --[click/spacebar]--> getReady
```

## Gravity and Velocity

The bird's vertical movement is governed by a simple physics model:

- **Gravity constant**: `0.32` pixels per frame (added to velocity each frame)
- **Flap strength**: `5.25` pixels (velocity is set to `-5.25` on each flap, sending the bird upward)
- **Velocity**: accumulates each frame; positive = falling, negative = rising

Each frame during gameplay:
```
velocity += gravity      // accelerate downward
bird.y += velocity       // update position
```

This creates a natural arc -- the bird rises quickly after a flap, decelerates, then falls with increasing speed.

## Bird Rotation

The bird visually tilts based on its velocity:

| Condition | Rotation |
|-----------|----------|
| `velocity <= 5.25` (rising) | -15 degrees (nose up) |
| `velocity >= 7.25` (falling fast) | 70 degrees (nose down), wing animation freezes |
| Between those values | 0 degrees (level) |

## Bird Animation

The bird has a 4-frame wing animation cycle: `[up, mid, down, mid]`. During the ready screen, frames advance every 20 ticks for a slow idle flap. During gameplay, frames advance every 4 ticks for rapid flapping.

Three bird color variants exist in the code (yellow, red, blue), though only the yellow bird is actively rendered during gameplay.

## Pipe Spawning

- Pipes spawn every **100 frames** (roughly every 1.7 seconds at ~59 FPS)
- Each pipe pair spawns at `x = canvas.width` (off-screen right)
- The Y position is randomized between `-260` and `-40`, determining the vertical placement of the gap
- **Gap size**: 85 pixels between top and bottom pipes
- **Scroll speed**: 2 pixels per frame (same as ground scroll speed)
- Pipes are removed from the array once they scroll fully off-screen (x < -55)

## Collision Detection

Collision uses axis-aligned bounding box (AABB) detection with the bird's circular radius approximated as a square:

```
bird bounding box:
  left   = bird.x - radius
  right  = bird.x + radius
  top    = bird.y - radius
  bottom = bird.y + radius
```

The bird (radius = 12px) is checked against:

1. **Top pipe**: collision if bird overlaps the top pipe rectangle
2. **Bottom pipe**: collision if bird overlaps the bottom pipe rectangle
3. **Ground**: collision if `bird.y + height/2 >= canvas.height - ground.height`
4. **Ceiling**: bird is clamped to `y = radius` (cannot fly above the canvas, but does not cause game over)

On pipe collision, `SFX_COLLISION` plays. On ground collision, `SFX_FALL` plays.

## Scoring

- Score increments by 1 when a pipe pair scrolls off the left edge of the canvas
- `SFX_SCORE` plays on each point
- The best score persists across rounds within the same browser session (stored in memory, not localStorage)
- On game over, if the current score exceeds the best score, the best score is updated
- Scores are rendered using sprite digit images (0-9) from the sprite sheet, not text

## Background and Ground Animation

- **Background**: scrolls at 0.2 pixels per frame (slow parallax effect). Three copies are tiled horizontally for seamless looping.
- **Ground**: scrolls at 2 pixels per frame (same speed as pipes). Two copies are tiled. Uses modulus to loop continuously.
- Both animations freeze on the ready screen and stop on game over.
