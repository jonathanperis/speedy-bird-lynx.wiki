# Code Walkthrough

The entire game lives in a single file: `main.js` (~600 lines). There are no build tools, no modules, and no dependencies.

## File Structure

```
flappy-bird/
  index.html       -- Canvas element and page structure
  style.css        -- Dark theme styling, Carter One font
  main.js          -- All game logic
  img/
    og-theme.png   -- Primary sprite sheet (bird, background, ground, UI screens)
    og-theme-2.png -- Secondary sprite sheet (pipes, score digits, alternate birds)
  audio/
    sfx_point.wav  -- Scoring sound
    sfx_wing.wav   -- Flap sound
    sfx_hit.wav    -- Pipe collision sound
    sfx_die.wav    -- Fall/death sound
    sfx_swooshing.wav -- State transition sound
```

## main.js Structure

The file is organized into three sections:

### 1. Declarations (top ~80%)

All game objects are declared as plain JavaScript objects with `render()` and `position()` methods:

| Object | Purpose |
|--------|---------|
| `gameState` | State machine (getReady=0, play=1, gameOver=2) |
| `bg` | Background rendering and parallax scrolling |
| `pipes` | Pipe spawning, scrolling, collision detection, and cleanup |
| `ground` | Ground tile rendering and scrolling |
| `map` | Array of 10 objects mapping digits 0-9 to sprite sheet coordinates |
| `score` | Score tracking, digit-based rendering for gameplay and game over screen |
| `bird` | Yellow bird -- physics, animation, rotation, collision with ground/ceiling |
| `bird1` | Red bird (defined but not used in active rendering) |
| `bird2` | Blue bird (defined but not used in active rendering) |
| `getReady` | "Get Ready" overlay screen |
| `gameOver` | "Game Over" overlay screen with score panel |

Each object contains:
- **Sprite coordinates**: `imgX`, `imgY`, `width`, `height` pointing into the sprite sheets
- **Canvas coordinates**: `x`, `y`, `w`, `h` for where to draw on screen
- **`render()`**: draws the object using `ctx.drawImage()`
- **`position()`**: updates coordinates and handles animation/physics per frame

### 2. Functions (game loop)

```javascript
let draw = () => {
    // Clear canvas with teal background
    // Render in order: bg, pipes, ground, score, bird, getReady, gameOver, score
}

let update = () => {
    // Update positions: bird, bg, pipes, ground
}

let loop = () => {
    draw()
    update()
    frame++
}

loop()                    // Initial call
setInterval(loop, 17)     // ~59 FPS (17ms per frame)
```

The render order matters -- later items are drawn on top of earlier ones. Score is rendered twice (before and after overlays) to ensure visibility.

### 3. Event Handlers

Two input listeners handle all user interaction:

- **`canvas.addEventListener('click')`** -- handles mouse/tap input
- **`document.body.addEventListener('keydown')`** -- handles spacebar (keyCode 32)

Both listeners follow the same logic:
1. If `getReady` state: transition to `play`
2. If `play` state: call `bird.flap()`, play flap sound, hide description text
3. If `gameOver` state: reset pipes and score, transition to `getReady`, play swoosh sound

## Canvas Setup

- Canvas size: **300 x 500** pixels (set in HTML attributes)
- Context: 2D (`getContext('2d')`)
- Background fill: `#00bbc4` (teal) cleared each frame before drawing

## Sprite Sheet Rendering

All graphics are drawn from two sprite sheets using `ctx.drawImage()` with 9 parameters:

```javascript
ctx.drawImage(image, imgX, imgY, width, height, canvasX, canvasY, drawWidth, drawHeight)
```

- `theme1` (`og-theme.png`): background, ground, bird (yellow) animation frames, get ready screen, game over panel
- `theme2` (`og-theme-2.png`): top/bottom pipes, score digit sprites (0-9), red bird frames, blue bird frames

## Score Rendering

Scores cannot use `ctx.fillText()` because the game uses sprite-based digits for authenticity. The `score.render()` method:

1. Converts the score number to a string
2. Extracts each digit (ones, tens, hundreds)
3. Looks up each digit's sprite coordinates in the `map` array
4. Draws them side-by-side, centered on the canvas

During gameplay, the score appears at the top center. On game over, both current and best scores are rendered on the game over panel at specific offsets.

## Key Constants

| Constant | Value | Notes |
|----------|-------|-------|
| Canvas width | 300px | |
| Canvas height | 500px | |
| Frame interval | 17ms | ~59 FPS |
| Bird gravity | 0.32 | Pixels/frame added to velocity |
| Bird flap | 5.25 | Velocity set to -5.25 on flap |
| Bird radius | 12px | Used for collision bounding box |
| Pipe gap | 85px | Vertical gap between top and bottom pipes |
| Pipe speed | 2px/frame | Horizontal scroll speed |
| Pipe spawn interval | Every 100 frames | ~1.7 seconds |
| Background speed | 0.2px/frame | Slow parallax |
| Ground speed | 2px/frame | Matches pipe speed |
