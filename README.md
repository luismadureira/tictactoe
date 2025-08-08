# Tic-Tac-Toe Game

A classic tic-tac-toe game built with React. This project demonstrates fundamental React concepts including state management, event handling, and component composition.

## Features

- **Interactive Gameplay**: Click on squares to place X or O marks
- **Turn Management**: Automatic alternating turns between players
- **Win Detection**: Automatically detects and displays the winner
- **Game Status**: Shows current player's turn or winner announcement
- **Clean UI**: Simple and intuitive game board interface

## Technologies Used

- **React** (v19.1.0) - Frontend framework
- **React Scripts** - Build tools and development server
- **CSS** - Styling and layout

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/luismadureira/tictactoe.git
   cd tictactoe
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. Open your browser and navigate to `http://localhost:3000`

## Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm eject` - Removes the single build dependency (irreversible)

## How to Play

1. The game starts with player X
2. Click on any empty square to place your mark
3. Players alternate turns (X and O)
4. The first player to get three marks in a row (horizontally, vertically, or diagonally) wins
5. If all squares are filled without a winner, the game is a draw

## Game Rules

The game follows standard tic-tac-toe rules:
- 3x3 grid board
- Two players: X and O
- Win conditions: 3 in a row, column, or diagonal
- Game ends when there's a winner or all squares are filled

## Project Structure

```
tictactoe/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── App.js              # Main game component
│   ├── index.js            # Application entry point
│   └── styles.css          # Game styling
├── package.json            # Project configuration
└── README.md              # Project documentation
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## Future Enhancements

Potential improvements for the game:
- Score tracking across multiple games
- Reset game functionality
- Highlight winning line
- Add animations and sound effects
- Implement AI opponent
- Responsive design for mobile devices

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created by [Luis Madureira](https://github.com/luismadureira)
