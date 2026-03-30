# Assets

## Sprite Sheets

The game uses two sprite sheets that contain all visual elements:

### `img/og-theme.png` (Primary)

Contains:
- **Background**: sky gradient with clouds and cityscape (276x228 pixels in the sheet)
- **Ground**: scrolling green ground tiles (224x112 pixels in the sheet)
- **Yellow bird**: 3 animation frames (wings up, mid, down) at 34x24 pixels each
- **Get Ready screen**: instruction overlay with tap icon (174x160 pixels)
- **Game Over screen**: score panel with medal area (226x158 pixels)

### `img/og-theme-2.png` (Secondary)

Contains:
- **Top pipe**: green pipe cap facing down (26x160 pixels in the sheet)
- **Bottom pipe**: green pipe cap facing up (26x160 pixels in the sheet)
- **Score digits**: sprite images for numbers 0-9 (~12x18 pixels each)
- **Red bird**: 3 animation frames (18x12 pixels each) -- defined in code but not actively used
- **Blue bird**: 3 animation frames (18x12 pixels each) -- defined in code but not actively used

### Other Images

- `img/001-wireframe.png` -- Wireframe mockup of the game screen
- `img/002-wireframe.png` -- Wireframe mockup of collision mechanics
- `img/001-screenshot.png` -- Screenshot of the finished game

## Audio Files

All sounds are WAV files located in the `audio/` directory:

| File | Variable | Trigger |
|------|----------|---------|
| `sfx_wing.wav` | `SFX_FLAP` | Each time the bird flaps (click/spacebar during play) |
| `sfx_point.wav` | `SFX_SCORE` | Each time a pipe pair is passed (score +1) |
| `sfx_hit.wav` | `SFX_COLLISION` | Bird collides with a pipe |
| `sfx_die.wav` | `SFX_FALL` | Bird hits the ground |
| `sfx_swooshing.wav` | `SFX_SWOOSH` | Transitioning from game over back to ready screen |

Audio is loaded at startup using `new Audio()` objects with their `.src` set to the file paths. Playback is triggered via `.play()` calls at the appropriate game events.

## Credits

- **Sprite sheet (og-theme.png)**: sourced from Google Images (as noted in the original README)
- **Sprite sheet (og-theme-2.png)**: sourced from [The Spriters Resource](https://www.spriters-resource.com/fullview/59894/)
- **Audio files**: sourced from [The Sounds Resource](https://www.sounds-resource.com/mobile/flappybird/sound/5309/)
- **Original game**: [Flappy Bird](https://en.wikipedia.org/wiki/Flappy_Bird) by Dong Nguyen / .Gears Studios
- **This implementation**: [noanonoa/flappy-bird](https://github.com/noanonoa/flappy-bird)
