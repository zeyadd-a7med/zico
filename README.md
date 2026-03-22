# Secret Number Challenge 🎯

## Overview
Secret Number Challenge is a fun, console-based guessing game written in **C++**.  
The player must guess a randomly generated secret number within a limited number of attempts, earning points based on difficulty level and performance.  

## Features
- **Difficulty Levels**  
  - Easy → number between 1 and 50  
  - Medium → number between 1 and 100  
  - Hard → number between 1 and 500  

- **Limited Attempts**  
  - Each round gives the player **7 attempts** to guess the secret number.  

- **Hints**  
  - "Too high!" if the guess is greater than the secret number.  
  - "Too low!" if the guess is smaller than the secret number.  

- **Scoring System**  
  - Points are awarded based on difficulty and number of attempts.  
  - Faster guesses earn more points.  
  - No points if the player fails to guess within the allowed attempts.  

- **High Score Tracking**  
  - The game keeps track of the highest score achieved during the session.  
  - A “New High Score!” message appears when the player beats their record.  

- **Replayability**  
  - After each round, the player can choose to play again or exit.  
  - Scores accumulate across rounds, making the game competitive and engaging.  

## How to Play
1. Compile the program using a C++ compiler (e.g., `g++ game.cpp -o game`).  
2. Run the executable (`./game` on Linux/Mac or `game.exe` on Windows).  
3. Choose a difficulty level.  
4. Enter guesses until you find the secret number or run out of attempts.  
5. Try to beat your **High Score**!  

## Example Gameplay
