# Alphabet Class

> alpha = Alphabet()

This object stores a dictionary where each letter of the alphabet corresponds to a color.
This is used to display a colored alphabet after each guess during gameplay.

## Methods

### reset_alpha

> Alphabet.reset_alpha()

Changes the color of each letter of the alphabet to 'white'


### print_alpha

> Alphabet.print_alpha()

Uses the stored dictionary to print each letter of the alphabet in its corresponding color on a single line


### modify_letter_color

> Alphabet.modify_letter_color(letter, color)

changes the color of a letter in the alphabet to a specified color

**Parameters:**

    letter : str

        the single letter that is to be modified. ex: 'b'

    color : str

        the color that the letter should be displayed in when printing. Can be a hex code or a standard color such as 'white' or 'green'


***

# Wordset Class

> words = Wordset(key, filename, description)

Wordset object handles displaying the menu information for a wordset and switching to that wordset when needed.

**Initialization Parameters:**

    key : str

        a short string that the player types into the menu to select the set

    filename : str

        name of wordset text file in wordsets folder. Do not include path, just the name of the file as it appears in its folder. ex 'words.txt'

    description : str
        
        description of wordset that will appear in the menu

## Methods

### get_key

> Wordset.get_key()

Returns the key string that was passed into the Wordset object during initialization


**Returns:**

    key : str

        a short string that the user types into the menu to select the set


### get_lengths

> Wordset.get_lengths()

Returns the length of the full wordset as well as the number of words that have been used from that set

**Returns:**

    Tuple containing (total, used)

    total : int

        Number of words in full set

    used : int
        
        Number of words that have been used from the set

### print_menu_entry

> Wordset.print_menu_entry()

Prints the entry for the wordset formatted for the menu

Example of what print statement looks like: 'key - description (used words)/(total words)"

### make_active_set

> Wordset.make_active_set()

Make this wordset the current active wordset for the game.


***

# Function Definitions

## Helper Functions

### clear_prev_line

> clear_prev_line()

Clears the previous line in the console


### print_green_word

> print_green_word(word)

prints a word to the console in green

**Parameters:**

    word : str

        the word that will be printed in green


### move_word_to_used_set

> move_word_to_used_set(used_word)

Deletes a word from its wordset and moves it to a corresponding set of used words


**Parameters:**

    used_word : str

        word that will be moved from its set to a used set


### get_stats_from_JSON

> get_stats_from_JSON()

Retrieve a dictionary of the player's stats from a JSON file


**Returns:**

    stat_dict : dict

        dictionary of player stats.
        Keys are the number of attempts it took for the player to get the answer correct.
        Values are the number of times they have guessed a word in that number of attempts.


### save_stats_to_JSON

> save_stats_to_JSON(stats_dict)

Saves a dictionary of player stats to a JSON file

**Parameters:**

    stats_dict : dict

        dictionary of player stats.
        Keys are the number of attempts it took for the player to get the answer correct.
        Values are the number of times they have guessed a word in that number of attempts.


### get_streaks_from_JSON

> get_streaks_from_JSON()

Returns a dictionary from a JSON file that contains information about how many games the player has won in a row

**Returns:**

    streak_dict : dict

        dictionary containing information about player win streaks
        Formatted as: {"current": int, "max": int}


### save_streaks_to_JSON

> save_streaks_to_JSON(streak_dict)

Save streak dictionary to a JSON file

**Parameters:**

    streak_dict : dict

        dictionary containing information about player win streaks
        Formatted as: {"current": int, "max": int}


### add_to_win_streak

> add_to_win_streak()

Record a win in the player's streak data. Updates the maximum streak size if applicable


### break_win_streak

> break_win_streak()

Set the player's win streak to zero



## Gameplay Functions

### get_word

> get_word()

Choose a random word from the current active wordset and return it to the player


**Returns:**

    word : str

        random word chosen from current active wordset


### print_win_message

> print_win_message(attempt_number)

Prints a win message which is worded differently based on how many attempts it took the player to get the correct answer

**Parameters:**

    attempt_number : int

        number of attempts it took the player to get the correct answer (1-6).

### record_win

> record_win(attempt_number)

Records the win in player stats and adds to the player's win streak.

**Parameters:**

    attempt_number : int

        number of attempts it took the player to get the correct answer (1-6).


### record_loss

> record_loss()

Records a loss in player stats in the player's streak data


### play_game

> play_game()

Handles the primary gameplay.

Generates a random word, allows the player to take guesses at the word, prints colored responses based on the player's answers, and calls for the recording of wins or losses.


## Menu Functions

### display_stats

> display_stats()

Displays the player's stats and streak data in a matplotlib window


### menu

> menu()

Displays a menu for the player that allows them to select a new wordset or view their stats.

Within this function is also where Wordset objects are created




## Game Structure

### get_stats()

> get_stats()

Allows the player to type in which game state they would like and then clears the screen

Edits the global `State` variable to there is no returns


### game_loop

> game_loop()

Continuous while loop that calls different functions based on the global `State` variable and allows the player to select a new state once the functions are done running




