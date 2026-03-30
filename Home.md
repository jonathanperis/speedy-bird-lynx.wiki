# Flappy Bird

A browser-based clone of the classic Flappy Bird game, built entirely with HTML5 Canvas and vanilla JavaScript.

This is a fork of [noanonoa/flappy-bird](https://github.com/noanonoa/flappy-bird).

## What Is This?

Flappy Bird is a side-scrolling game where you control a bird flying through gaps between pipes. Tap or press spacebar to flap and stay airborne. Each set of pipes you pass earns one point. Hit a pipe or the ground and it is game over.

## Technology

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 with `<canvas>` |
| Styling | CSS3 (Carter One font, dark background) |
| Logic | Vanilla JavaScript (no frameworks) |
| Rendering | Canvas 2D API with sprite sheets |
| Audio | HTML5 `<audio>` elements (WAV files) |

## How to Play

1. Open `index.html` in any modern browser
2. Click the canvas or press **Spacebar** to start
3. Each click/spacebar press makes the bird flap upward
4. Navigate through the gaps between pipes
5. Your score increases by 1 for each pipe pair you pass
6. On game over, your current score and best score are displayed
7. Click or press spacebar to restart

## Pages

- [[Game Mechanics|game_mechanics]] -- Gravity, collision, scoring, and game states
- [[Code Walkthrough|code_walkthrough]] -- How main.js is structured
- [[Assets|assets]] -- Sprites, audio files, and credits
- [[Getting Started|getting_started]] -- How to run locally
