# Code Walkthrough

## File Structure

```
flappy-bird/
├── index.html    # Canvas container
├── main.js       # All game logic (~300 lines)
├── style.css     # Page styling
├── img/          # Sprites and backgrounds
└── audio/        # Sound effects
```

## main.js Structure

### Canvas Setup
- Creates a 2D canvas context
- Sets canvas dimensions

### Game Objects

**Bird:**
- Position (x, y), velocity, size
- Animated sprite frames (wing up, mid, down)
- Rotation based on velocity

**Pipes:**
- Array of pipe objects with x, y, scored flag
- Generated with random gap positions

### Game Loop

Uses `requestAnimationFrame` for smooth 60fps rendering:

```
function loop() {
  update()    // physics, collision, scoring
  draw()      // render all objects
  requestAnimationFrame(loop)
}
```

### Score Rendering
Uses sprite-based digit rendering — each digit (0-9) is cut from a sprite sheet rather than using text fonts.

### Sound Effects
- **Fly** — on flap
- **Score** — on point gained
- **Collision** — on pipe hit
- **Fall** — on falling after collision
- **Game Over** — on ground hit
