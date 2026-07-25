# N-Queens Visualizer

An interactive web-based visualizer for the classic N-Queens puzzle, built with vanilla JavaScript.

## Features

- **Dynamic Chessboard Interface** – Visualize N-Queens solutions on an interactive board
- **Multiple Solutions** – View all unique arrangements for a given board size (1–8)
- **Step-by-Step Animation** – Watch the backtracking algorithm in action with color-coded validation
- **Adjustable Speed** – Control animation speed via a slider
- **Arrangement Count** – Displays total possible solutions for the selected board size

## How to Use

1. Open `index.html` in a browser
2. Enter the number of queens (1–8)
3. Click **Play** to start visualization
4. Use the slider to adjust animation speed

## Algorithm

The solver uses **backtracking** with recursive depth-first search:

- Places queens row by row
- Validates each placement (column, upper-left diagonal, upper-right diagonal)
- Backtracks when a dead-end is reached
- Records each complete solution found

## Technologies Used

- HTML
- CSS
- JavaScript (ES6+)

## Project Structure

```
├── index.html      # Main HTML entry point
├── style.css       # Stylesheet
├── app.js          # Application logic and visualizer
└── README.md       # Project documentation
```
