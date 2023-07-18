## Resetting the game

After playing the game stats will have been generated and words will have been moved from their original sets into sets of used words where they can no longer be played. In order to reset the game to its initial state, run `full_game_reset.py`. This will do the following:
- Set max streak and current streak equal to zero
- Set all items in stats.json equal to zero
- Move all words from their used sets back into their original wordsets, opening the potential for them to appear in play again

**NOTE:** There is no way to undo these changes once `full_game_reset.py` is done running.
