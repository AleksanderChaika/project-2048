# 2048 Game

A browser-based implementation of the classic **2048** puzzle game built with **Vanilla JavaScript**. Merge tiles with the same value, reach the **2048** tile, and achieve the highest score possible.

---

## Live Preview

 **Demo:**  
https://aleksanderchaika.github.io/project-2048/

---

## Technologies Used

- **Vanilla JavaScript (ES6+)** — Game logic and tile movement
- **HTML5** — Semantic page structure
- **SCSS (Sass)** — Styling and layout
- **ESLint** — Code quality and consistency

---

## Getting Started

### Prerequisites

Before running the project, make sure you have installed:

- Node.js (v18 or higher recommended)
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/AleksanderChaika/project-2048.git
```

Navigate to the project directory:

```bash
cd project-2048
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

Open your browser:

```text
http://localhost:3000
```

---

## Features

### Game Board

- Classic **4×4** playing field
- Random generation of starting tiles (**2** or **4**)
- A new tile appears after every valid move

### Controls

- Keyboard controls using **Arrow Keys**

### Tile Merging

- Tiles with the same value merge into one
- Each tile can merge only once per move
- Score increases after every successful merge

### Score

- Current score is updated after every move

### Game States

- Win detection when the **2048** tile is reached
- Automatic **Game Over** detection when no moves remain

### New Game

- Start a new game at any time
- Reset the board and score

### User Interface

- Clean and intuitive interface
- Color-coded tiles
- Win and Game Over messages

---

## Controls

| Key | Action |
|------|--------|
| ↑ | Move Up |
| ↓ | Move Down |
| ← | Move Left |
| → | Move Right |

---

## Known Limitations

The current version focuses on the core gameplay.

Not implemented yet:

- Mobile version
- Touch and swipe controls
- Tile movement animations
- Sound effects
- Saving game progress
- Undo functionality

---

## Project Structure

```text
src/
├── modules/
├── styles/
├── scripts/
└── index.html
```

---

## Author

**Aleksander Chaika**

GitHub: https://github.com/AleksanderChaika
