The following steps outline how to add new wordsets to the game.

## Creating the set

A wordset must be formatted as a list of 5-letter words, each word on its own line in a `.txt` file


Sets of this format can be created from any body of plaintext by using the functions in 'create_wordlist.py`. This file contains two functions:

> add_to_wordset(filepath, new_filename)

> remove_duplicates(wordset_filepath)

add_to_wordset() takes the filepath of the body of plaintext (relative path included) as an argument. This function extracts every unique 5 letter word from a body of text and places them with correct formatting in a text file in the wordsets/ folder. The name of this text file is specified by the new_filename argument. This function uses the append method, so multiple bodies of plaintext can be added to the same wordset. After this is done, remove_duplicates() will need to be called on the wordset to remove duplicate words that may have appeared in the different plaintext files.

**Example:**
```python
add_to_wordset('files/bee_movie_script.txt', 'movies.txt') #add all 5 letter words from bee movie script to movies wordset
add_to_wordset('files/megamind_script.txt', 'movies.txt') #add words from megamind script to the movies wordset
remove_duplicates('wordsets/movies.txt') #remove any duplicate words from set
```

## File Organization

After the wordset has been created, it must be in the wordsets/ directory. In addition, it is necessary to create a text file for used words to be stored in the used_wordsets/ directory. For example if you create a wordset called 'new_words.txt' in the wordsets folder, you must create an empty text file called 'new_words_USED.txt' in the used_wordsets/ folder.


## Implementation in `main.py`

To implement a new wordset in the game after it has been created and all files are in order only two lines of code need to be modified. First, it is necessary to create a new Wordset() object within the function menu() in `main.py`. Further information on these objects can be found [here](https://github.com/Gabe-Nelson/command-line-wordle/wiki/Main-Documentation#wordset-class). Then you must add this object to the list called *wordset_list* also in the menu() function. Then your new wordset should be fully implemented.