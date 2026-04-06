# Tic Tac Toe Game

A classic Tic Tac Toe game built with HTML, CSS, and JavaScript. This project demonstrates fundamental web development concepts and JavaScript programming techniques.

## 🎮 Features

- Interactive 3x3 game board
- Two-player gameplay (X and O)
- Win detection for all possible winning combinations
- Game reset and new game functionality
- Responsive design with modern UI
- Visual feedback with hover effects and animations

## 🚀 How to Play

1. Players take turns clicking on empty squares
2. Player O goes first, then alternates with Player X
3. The first player to get three marks in a row (horizontally, vertically, or diagonally) wins
4. Use the "Reset Game" button to clear the board and start over
5. Use the "New Game" button to start a fresh game after a win

## 🛠️ JavaScript Concepts Demonstrated

This project showcases several key JavaScript concepts and techniques:

### 1. **DOM Manipulation**
- **querySelector & querySelectorAll**: Selecting HTML elements for interaction
- **innerText**: Setting text content of elements
- **classList.add/remove**: Adding and removing CSS classes dynamically
- **disabled property**: Enabling/disabling button elements

### 2. **Event Handling**
- **addEventListener**: Attaching click event listeners to game board buttons
- **Event-driven programming**: Responding to user interactions

### 3. **Arrays and Data Structures**
- **Multidimensional arrays**: `winPatterns` array containing winning combinations
- **Array indexing**: Accessing specific elements in the NodeList of boxes

### 4. **Control Flow**
- **Conditional statements (if-else)**: Managing player turns and win conditions
- **Boolean variables**: `turnO` flag to track current player
- **Loops**: `for...of` loops for iterating over collections

### 5. **Functions**
- **Arrow functions**: Modern function syntax for event handlers and utilities
- **Function declarations**: Traditional function definitions for game logic
- **Higher-order functions**: Using `forEach` to attach event listeners

### 6. **Template Literals**
- **String interpolation**: Creating dynamic messages with backticks and `${}`

### 7. **Variable Scoping**
- **let declarations**: Block-scoped variables for modern JavaScript practices

### 8. **Game Logic Implementation**
- **State management**: Tracking game state (turns, winner)
- **Algorithmic thinking**: Implementing win detection algorithm
- **Separation of concerns**: Organizing code into logical functions

## 📁 Project Structure

```
TIC_TAC_TOE_JS/
├── index.html      # Main HTML structure
├── style.css       # CSS styling and animations
├── app.js          # JavaScript game logic
└── README.md       # Project documentation
```

## 🖥️ Installation & Usage

1. **Clone or download** the project files to your local machine
2. **Open** `index.html` in any modern web browser
3. **Start playing** by clicking on the game board squares

No additional dependencies or server setup required - it's a pure client-side application!

## 🎨 Styling Features

- **CSS Grid/Flexbox**: Responsive layout using flexbox
- **Modern CSS**: Backdrop filters, gradients, and transitions
- **Responsive design**: Uses viewport units (vmin) for scalability
- **Visual feedback**: Hover effects and click animations
- **Color coding**: Different colors for X and O players

## 🔧 Browser Compatibility

Works in all modern browsers that support:
- ES6+ JavaScript features
- CSS Flexbox and Grid
- Modern DOM APIs

## 📚 Learning Outcomes

This project is perfect for learning:
- Basic game development concepts
- DOM manipulation techniques
- Event-driven programming
- CSS styling and animations
- JavaScript best practices
- Code organization and structure

## 🤝 Contributing

Feel free to fork this project and experiment with:
- Adding AI opponent
- Implementing score tracking
- Creating different board sizes
- Adding sound effects
- Implementing multiplayer over network

## 📄 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

---

**Built with ❤️ using vanilla JavaScript**