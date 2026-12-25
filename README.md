# Guess The Word Game

A Wordle-style word game in the browser: pick a category, then guess the hidden word in 6 tries with color feedback on every letter — and 2 hints if you get stuck.

<img src="logo.png" alt="Guess The Word Game logo" width="160">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black)

**Live demo:** https://alkeenani.github.io/Guess-The-Word-Game/

![Guess The Word Game](docs/screenshot.svg)

## How to play

1. Choose a category: **Food, Animals, Names, Activities, Nature, Places, Technology,** or **Adjectives**.
2. Type your guess letter by letter — focus moves to the next box automatically, and arrow keys, Backspace, and Enter all work as you would expect.
3. Press **Check Word** (or Enter). Each letter is colored:
   - **In place** — the letter is right and in the correct position
   - **Not in place** — the letter exists in the word, but somewhere else
   - **Incorrect** — the letter is not in the word at all
4. You have **6 tries** and **2 hints**. A hint fills in one correct letter for you.
5. Win and a congratulations popup names the word; run out of tries and the game reveals it. **New Game** starts over with a fresh category choice.

## Features

- 8 word categories, each with its own word list; a random word is picked per game
- 6 tries × 6 letter boxes, generated dynamically in JavaScript
- Per-letter color feedback with an on-screen color key
- 2 hints per game that reveal a correct letter in place
- Keyboard-first input: auto-advance, arrow-key navigation, smart Backspace, Enter to check
- Animated popup dialogs for warnings, winning, and game over (reusable `showPopUp` module)
- Responsive layout down to small phones

## Tech stack

- **HTML5** — game board, category picker, color key
- **CSS3** — letter boxes, feedback colors, responsive breakpoints (`guess.css`)
- **Vanilla JavaScript (ES Modules)** — game logic in `guess.js`, popup component in `popup.js`

## Getting started

No build step or dependencies. Because the game uses ES modules, serve it over HTTP instead of opening the file directly:

```bash
git clone https://github.com/alkeenani/Guess-The-Word-Game.git
cd Guess-The-Word-Game
python -m http.server 8000
# then open http://localhost:8000
```

## Project structure

```text
Guess-The-Word-Game/
├── index.html   # Board, category picker, color key
├── guess.css    # Letter boxes and feedback colors
├── guess.js     # Categories, word lists, checking, hints, keyboard handling
├── popup.js     # Reusable animated popup module
└── logo.png     # Game logo / favicon
```

## What I learned

- Building a complete game loop in vanilla JavaScript: state, input validation, win/lose conditions
- Keyboard UX details — focus management across inputs, arrow navigation, and Backspace behavior
- Splitting reusable UI (the popup) into its own ES module instead of one big script

## Author

**Mohamed Ebrahim** — MERN Stack / Front-End Developer

- Portfolio: https://my-portfolio-alkenani.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mohamed-alkenani/
- GitHub: [@alkeenani](https://github.com/alkeenani)
