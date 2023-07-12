# Dependencies 

The program was built using Python 3.11.2

External modules are outlined in `requirements.txt` and were installed using pip:

```
pip install matplotlib
pip install termcolor
```


# Running the Program

Once all required dependencies are installed, the game can be played by running `main.py`


# Gameplay and Rules

The game primarily uses the rules of standard [Wordle](https://www.nytimes.com/games/wordle/index.html) which can be found on the New York Times' website. They are as follows:
- The player has 6 tries to guess a word
- The color of letters will change based on their position in the word
    - Yellow letters appear in the word but are in the wrong position
    - Green letters are in the word and in the correct position
    - Grey/White letters aren't in the word at all

There are two key gameplay differences between this game and traditional Wordle:
- Players are not limited to one guess every 24 hours and can play the game continuously for as long as they'd like
- Guesses are not checked against the dictionary, meaning guesses don't have to be 'real words'

<p align="center">
  <img width="787" alt="Example of Gameplay" src="https://github.com/Gabe-Nelson/command-line-wordle/assets/64173462/0aa3f63b-b23c-4b17-a41e-f663e2611d26">
</p>

The game also has a menu where players can select a new wordset or see their gameplay stats. To select one of these options, type the code that appears on the left of the description (ex: 'basic') and press enter. In addition to giving information about each wordset, the menu also displays how many words from that set have been completed next to the description.

<p align="center">
<img width="821" alt="Game Menu" src="https://github.com/Gabe-Nelson/command-line-wordle/assets/64173462/eeeb32e6-4ee6-406e-962e-0b50ecb2a514">
</p>