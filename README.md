✊✋✌️ Rock Paper Scissors Tournament

A text-based terminal game written in Python, built as the Week 1 project of the bootcamp. You play against the computer, and the first one to win 3 rounds wins the tournament. 🏆

🎯 Learning Objective

The goal of this project is to put the Week 1 Python fundamentals into practice by building a complete, playable program from scratch. It covers:

Lists and dictionaries to store valid options, the game rules and the game state.
Functions, each one with a single, clear job and a docstring.
Flow control (if / elif / else) to decide who wins each round and when the game ends.
Loops (while) to keep the game running and to repeat questions until the input is valid.
Modules from the standard library (random, time).
Input validation so wrong keys never break the game.
Planning before coding: deciding what goes in and what comes out of each function before writing it.
🎮 Game Features
🤖 Play against the computer, which chooses Paper, Scissors or Rock at random.
🏆 First to 3 round wins takes the tournament.
🤝 Ties don't count: the round is simply played again.
✅ Input validation: the game keeps asking until you type a valid option. Lowercase letters are accepted.
🚪 Quit at any time by typing Q.
⏳ A short pause ("The computer is choosing...") before the computer reveals its choice.
📣 Clear messages after every round (win, lose or tie) and the score after every round.
🎉 Win and lose messages at the end of the tournament.
🕹️ How to Play
Run the game (see How to Run).
When asked, type one of the following options and press Enter:
Key	Meaning
R	✊ Rock
P	✋ Paper
S	✌️ Scissors
Q	🚪 Quit the game
Rock beats Scissors, Scissors beats Paper, and Paper beats Rock.
The first player to reach 3 wins takes the tournament.

🧩 Modules

📦 Python modules used

Module	What it is used for
random	random.choice picks the computer's move.
time	time.sleep adds a short pause before the computer's move is shown.

🛠️ Functions

Function	Description
create_newgame()	Returns a new game_state dictionary with all counters at zero.
player_choice()	Asks the player for an option and repeats the question until it is valid (P, S, R or Q).
computer_choice()	Returns a random option (P, S or R) for the computer.
decide_round_winner(player, computer)	Compares both choices using rules and returns "player", "computer" or "tie".
show_score(game_state)	Prints the current score of the player and the computer.
play_tournament()	Main function: runs the rounds in a loop, updates the score and ends the game when someone reaches 3 wins or the player quits.

🗂️ Data structures

rules: dictionary that says which option beats which ({"P": "R", "R": "S", "S": "P"}).
game_state: dictionary that keeps track of the game: round, gamer_wins, machine_wins and game_over.
🚀 How to Run
Make sure you have Python 3 and Jupyter installed.
Open main.ipynb in Jupyter.
Choose Kernel > Restart & Run All (the last cell calls play_tournament() and starts the game).
Play by typing your choices in the input box that appears under the last cell.

💡 Possible Improvements

Add an introduction message ("Are you ready?") and a "Play again?" option.
Add an extra option beyond Rock, Paper and Scissors.
Build the list of valid options directly from the rules dictionary using a list comprehension.
