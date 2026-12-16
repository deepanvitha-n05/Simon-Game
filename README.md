# 🎮 Simon Game

An interactive memory-based sequence game built using **HTML, CSS, JavaScript, and jQuery**.

Challenge your memory by remembering and repeating an increasingly long sequence of colors and sounds!

##  About the Project

Simon Game is a browser-based memory game where players must observe a sequence of colored buttons and repeat the same sequence in the correct order.

With every successful round, the game adds a new color to the sequence, making it progressively more challenging.

One incorrect selection ends the game!

##  Features

- Random color sequence generation.
- Four interactive colored buttons.
- Sound effects for each button.
- Visual animations for button interactions.
- Increasing difficulty with every level.
- Automatic answer validation.
- Game-over detection.
- Restart functionality.

##  How to Play

1. Open the game in your browser.
2. Press any keyboard key to start.
3. Watch the first color flash and listen to its sound.
4. Click the corresponding colored button.
5. Remember the sequence as new colors are added.
6. Repeat the complete sequence in the correct order.
7. One incorrect selection ends the game.
8. Press any key to start a new game.

##  Technologies Used

- **HTML5** – Structures the game interface.
- **CSS3** – Styles the buttons and animations.
- **JavaScript** – Implements game logic, random sequence generation, and answer validation.
- **jQuery** – Handles DOM manipulation, event handling, and animations.

##  Project Structure

```text
Simon-Game/
│
├── index.html
├── styles.css
├── game.js
│
├── sounds/
│   ├── green.mp3
│   ├── red.mp3
│   ├── yellow.mp3
│   ├── blue.mp3
│   └── wrong.mp3
│
└── README.md
```

##  Concepts Learned

- JavaScript arrays and variables.
- Random number generation using `Math.random()`.
- Functions and conditional statements.
- Event handling (keyboard and mouse events).
- DOM manipulation.
- jQuery selectors and animations.
- Sequence generation and validation.
- Game state management.
- Using `setTimeout()` for delayed execution.

##  How to Run Locally

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project folder:

   ```bash
   cd Simon-Game
   ```

3. Open `index.html` in your browser.

4. Press any key to start playing!
