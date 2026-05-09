# Game of Life: Integrated Lab

A browser-based [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) simulation with an interactive pattern designer.

## Features

- **Live drawing** — Click or drag on the big grid to draw cells while the simulation runs
- **Pattern Designer** — Design custom patterns in the mini canvas and inject them randomly into the grid
- **Cell Color picker** — Choose any colour for live cells
- **Configurable grid size** — Set columns and rows to any size you like

## Live Demo

Deployed on Cloudflare Pages — see the URL after running `wrangler pages deploy`.

## Run Locally

Just open `public/index.html` in any modern browser — no build step required.

## Deploy to Cloudflare Pages

```bash
wrangler pages deploy public --project-name game-of-life-lab
```
