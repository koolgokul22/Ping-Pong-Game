# Ping Pong Game

**Ping pong in the browser, written in plain JavaScript with ES modules and classes: you control the left paddle with your mouse and play against a computer paddle.**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

**[Live demo](https://gokulpingpong.netlify.app/)**

<!-- Add a screenshot or GIF here once you have one, e.g. ![Ping Pong](docs/screenshot.gif) -->

## How to play

Move your mouse up and down to move your paddle. The ball speeds up over time. You score when the ball gets past the computer's paddle, and the computer scores when it gets past yours.

## How it works

```mermaid
flowchart LR
    L["requestAnimationFrame loop<br/>script.js"] --> B["Ball.update()<br/>move, bounce, speed up"]
    L --> P["Paddle.update()<br/>computer follows the ball"]
    L --> S["Score check<br/>reset after a point"]
    M["mousemove"] --> PP["Player paddle position"]
```

- `Ball.js` holds position, direction and speed, and bounces off the top, the bottom and both paddles.
- `Paddle.js` holds a paddle's position. The computer paddle moves toward the ball at a capped speed, so it can be beaten.
- `script.js` runs the game loop, reads the mouse, updates the score and slowly shifts the colour hue.

## Run locally

No build step or dependencies. Because the scripts are ES modules, serve the folder rather than opening the file directly:

```bash
git clone https://github.com/koolgokul22/Ping-Pong-Game.git
cd Ping-Pong-Game
npx serve .                     # or: python3 -m http.server
```

## Project structure

```
index.html   score, ball and paddles
script.js    game loop, input and scoring
Ball.js      Ball class
Paddle.js    Paddle class
styles.css   layout and colours
```
