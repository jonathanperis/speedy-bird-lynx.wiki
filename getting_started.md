# Getting Started

## Quick Start

No build tools, no dependencies, no installation. Just open the HTML file.

### Option 1: Open Directly

1. Clone the repository:
   ```bash
   git clone https://github.com/jonathanperis/flappy-bird.git
   cd flappy-bird
   ```
2. Open `index.html` in your browser:
   ```bash
   open index.html        # macOS
   xdg-open index.html    # Linux
   start index.html       # Windows
   ```

### Option 2: Local HTTP Server

Some browsers restrict `file://` access for audio. If sounds do not play, serve the files over HTTP:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (if npx is available)
npx serve .

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

### Option 3: Play Online

The original deployment is available at:
**https://noanonoa.github.io/flappy-bird/**

## Controls

| Input | Action |
|-------|--------|
| Left click on canvas | Flap / Start / Restart |
| Spacebar | Flap / Start / Restart |

## Browser Compatibility

The game uses standard HTML5 Canvas and Audio APIs. It works in all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

No polyfills or transpilation are needed. The JavaScript is vanilla ES6 (let, arrow functions, template literals).

## Project Structure

```
flappy-bird/
  index.html          -- Entry point, contains the canvas element
  style.css           -- Page styling (dark background, centered layout)
  main.js             -- All game logic (~600 lines)
  img/
    og-theme.png      -- Primary sprite sheet
    og-theme-2.png    -- Secondary sprite sheet
    001-wireframe.png -- Design wireframe
    002-wireframe.png -- Collision wireframe
    001-screenshot.png-- Game screenshot
  audio/
    sfx_wing.wav      -- Flap sound
    sfx_point.wav     -- Score sound
    sfx_hit.wav       -- Collision sound
    sfx_die.wav       -- Death sound
    sfx_swooshing.wav -- Transition sound
```
