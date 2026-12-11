# relaxing-blocks

A calm, no-pressure falling-blocks puzzle game that runs in your browser. There's no game over, no score to chase, and no timer. Just stack, clear lines and unwind.

## Play it

Open the GitHub Pages link for this repo in a desktop browser. It needs a keyboard, so phones and tablets aren't supported yet.

## Controls

| Key | Action |
| --- | --- |
| ← → | Move left / right |
| ↑ | Rotate |
| ↓ | Soft drop |
| Space | Hard drop |
| P | Pause / resume |
| Q W E | Force the next piece to be I, L or J |
| A S D | Force the next piece to be Z, S or T |

## What makes it relaxing

The speed slider goes from 1 (one step per second) to 10 (fast). It starts at 4 and you can change it at any time.

There's no game over. If your stack gets within 4 rows of the top, the bottom 4 rows quietly disappear and you keep playing.

Long straight pieces are generous: they show up 25% of the time, and the other pieces share the rest evenly.

You can pick your next piece with the force keys whenever you need a specific shape.

The colours are inspired by Adventure Time: BMO turquoise, Jake yellow, Bubblegum pink, Finn green, Flame Princess red, Lumpy Space purple and Ice King blue.

## How it's built

It's a single `index.html` file with plain HTML, CSS and JavaScript. There are no libraries and no build step. The board is a 10 × 20 grid drawn on an HTML `<canvas>`, and a `requestAnimationFrame` loop updates it.

## About

This is a learning project for exploring HTML and JavaScript basics.
