# 2048 Game

A browser version of the classic 2048 puzzle game. Slide the tiles with the arrow keys, merge equal numbers and try to reach the **2048** tile.

**[Play the game](https://mursalovaa.github.io/2048-game/)**

## Features

- 4x4 game field controlled with the keyboard arrow keys
- Equal tiles merge into one tile with a doubled value (a tile merges only once per move)
- A new tile (2 or 4, with a 10% chance of 4) appears after each move
- Score increases by the sum of all merged tiles
- Win message when the 2048 tile appears
- Game over message when no moves are left
- Start and Restart button

## Technologies

- JavaScript (ES6+)
- HTML5
- SCSS

## How to run locally

```bash
git clone https://github.com/mursalovaa/2048-game.git
cd 2048-game
npm install
npm start
```