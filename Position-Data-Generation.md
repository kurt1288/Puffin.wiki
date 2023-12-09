## Creating Position Data

This page is mostly what I've learned through the process of getting my datagen to work. Consider this to be more of a general guide or knowledge base rather than any sort of "source of truth".

### Collection Methods
The idea behind how to generate data (i.e. positions) is simple enough: play lots of games. How the positions are collected from those games can vary, but there are two good methods:

1. Using the cutechess-cli, configure your engine to play against itself for a set number of games and convert the PGN output to positions
2. Create your own set of functions to run your engine to "play" games, and save the positions as the games are played.

Both methods ultimately accomplish the same thing, but I will be focusing on the 2nd method.

### How?
Getting positions from a game goes like this:

1. Starting from the `startpos`, make either `N` or `N + 1` **random** moves (but don't save these positions). The moves need to be randomly made to ensure you get a variety of starting positions. As for the value of `N`, you don't really need or want opening positions, so avoid picking a value that is too low. 8 is a good number to start with, as it gives a large variation in positions in which to start the actual game from. And why `N + 1`? You don't want every game to start with the same side to move, as that will skew the overall results. If you randomly choose between making, say, 8 or 9 moves you'll get some positions that begin with white making the first move and some beginning with black. There are a few things to watch out for here:
   1. After making the required number of moves (N or N + 1), don't bother with the game if in checkmate or stalemate.
   2. As you're making the moves, remember to check for their legality (if you have a pseudo-legal move generator)
2. After getting a random starting position, do a "quick" search to some fixed depth (deeper is better, but you also don't want it to take very long). If this search returns an evaluation value that is too far from 0, the position is probably already too much in favor of one side so it shouldn't be used. If that's the case, start at #1 above again.
3. Now you start "playing" the game (i.e. making moves).
   1. Search from the position. You want the search to be fast, but still get reasonable moves. Methods include fixed depth, fixed nodes, and fixed time.