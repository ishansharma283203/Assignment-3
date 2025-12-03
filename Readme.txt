#Game Development - Assignment 3

## 1. Overview of Game

It's a simple terminal-based game that is written in C language where the player tries to guess a secret number.
The program gives helpful hints—Too High or Too Low—until the correct number is guessed.

This game is perfect for beginners learning loops, conditionals, and basic input handling in C.

## 2. Game Idea

Here the computer selects a secret number within a fixed range (commonly 1 to 100).
The player must guess the number based on hints provided by the game.
The goal is to guess the correct number in the minimum number of attempts.

## 3. Rules of Game

The computer internally stores a secret number.

The player enters a guess each turn.

After every guess:

If the guess is too high, the system displays:
 “Too high! Try again.”

If the guess is too low, the system displays:
 “Too low! Try again.”


The game ends when the player guesses the correct number.

The program displays the total attempts taken.

## 4. Controls

Enter a number (within the valid range, e.g., 1–100).

Press Enter to submit your guess.

Continue until you find the correct number.

## 5. Features

Simple, beginner-friendly code

Uses loops and conditional logic

Provides real-time hints (too high/too low)

Tracks number of attempts

Runs in any C compiler or terminal

Great example of user input + decision-making

## 6.Sample Screenshot

=== Number Guessing Game ===
I have selected a number between 1 and 100.
Try to guess it!

Enter your guess: 50
Too high! Try again.

Enter your guess: 20
Too low! Try again.

Enter your guess: 30
Too high! Try again.

Enter your guess: 25
Congratulations! You guessed it in 4 attempts!
