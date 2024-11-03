# Overview
Tic-Tac-Toe with Minimax AI is a web-based game that lets players compete against an AI opponent powered by the Minimax algorithm, enhanced with alpha-beta pruning. This makes the AI highly strategic, capable of optimal decision-making to ensure it never loses. This project serves as both a classic game and a demonstration of how AI algorithms work in competitive gameplay.
# Table of Contents
* [Game Rules](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#game-rules)
* [Project Features](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#project-features)
* [Technical Details](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#technical-details)
* [Minimax Algorithm](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#minimax-algorithm)
* [Alpha-Beta Pruning](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#alpha-beta-pruning)
* [Development](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#development)
* [Technologies Used](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#technologies-used)
* [Setup and Installation](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#setup-and-installation)
* [Code Structure](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#code-structure)
* [Future Enhancements](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#future-enhancements)
* [Credits](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI/wiki/_new#credits)
# Game Rules
Tic-Tac-Toe is a simple two-player game where each player takes turns marking a cell in a 3x3 grid. The objective is to align three marks (either Xs or Os) vertically, horizontally, or diagonally. In this project:

* Player X is controlled by the user.
* Player O is controlled by the AI, which is programmed to play optimally
# Project Features
* AI Opponent: The AI uses the Minimax algorithm to make optimal moves, ensuring it never loses to the player.
* Alpha-Beta Pruning: Enhances the efficiency of the Minimax algorithm by pruning unnecessary branches.
* Interactive UI: A user-friendly interface that updates instantly with each player’s move.
* Reset Button: Players can restart the game anytime, encouraging replayability.
# Technical Details
## Minimax Algorithm
The Minimax Algorithm is a recursive, decision-making algorithm in game theory. It helps the AI predict and evaluate all possible moves in each state of the game and choose the one that maximizes its chances of winning or drawing, never allowing it to lose. Here's a simplified breakdown:

1. Simulating Moves: The AI evaluates possible moves for both itself and the player.
2. Assigning Scores: It assigns a score to each possible outcome: +1 for a win, -1 for a loss, and 0 for a draw.
3. Choosing Optimal Moves: The AI recursively evaluates moves and selects the one with the best outcome.
## Alpha-Beta Pruning
Alpha-beta pruning optimizes the Minimax algorithm by eliminating branches that do not affect the final decision. It maintains two values, alpha and beta, which represent the minimum and maximum scores that the AI and player are guaranteed, respectively. If a move doesn't improve the AI's position, it is "pruned," or skipped, improving performance.
# Development
## Technologies Used
* HTML & CSS for the user interface and layout
* JavaScript for game logic, Minimax algorithm, and AI decision-making
## Setup and Installation
1. Clone the repository: git clone <[repository-url](https://github.com/Rahul2512002/Tic-Tac-Toe-with-Minimax-AI.git)>
2. Navigate to the project folder: cd TicTacToe-AI
3. Open index.html in a browser to start playing.
## Code Structure
* index.html: Contains the structure of the game board.
* style.css: Styles for the game layout, colors, and animations.
* script.js: Main JavaScript file where the game logic, Minimax algorithm, and alpha-beta pruning are implemented.
## Future Enhancements
* Difficulty Levels: Allow users to choose between easy, medium, and hard AI settings by adjusting the depth of the Minimax calculations.
* Two-Player Mode: Option to switch from single-player to two-player mode.
* Enhanced Graphics and Sound: Adding animations, transitions, and sound effects to create a more engaging experience.
# Credits
The Tic-Tac-Toe with Minimax AI project is inspired by classic AI algorithms and designed for educational purposes, demonstrating how artificial intelligence can enhance game playability.