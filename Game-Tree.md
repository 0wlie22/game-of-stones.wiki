# Game state overview
Game states are described as a 9-digit number in a format `TFFFRRSSS`, where:
* `T` - Describes which player is taking a turn (1 or 2).
* `FFF` - Describes the point count of the first player (009 if the player has 9 points).
* `RR` - Describes the remaining amount of stones on the table.
* `SSS` - Describes the point count of the second player (009 if the player has 9 points).

***

## Class gameTree
This class provides tree data and associated methods.

Tree data is stored in an irregular 2d array where each level contains the associated game states.

(Yes, the class is just to store an array)

## Methods
### __init__(self, starting_state, height)
* `starting_state` - Initial game state
* `height` - Optional. Generates the tree to a certain height. By default generates a full tree.

Constructor for the game tree.

### findParent(game_state)
* `game_state` - The game state for which to find respective parent states

Returns an array of parents for the game state. If none are found, the result array will be empty.

### findChildren(game_state)
* `game_state` - The game state for which to find respective child states

Returns an array of children for the game state. If bound by game rules, the result array will be empty.

## Additional methods
`tree_utils.py` mostly contain functions for the aforementioned methods.

Currently, there is only one additional static method

### generateGameState(stones, player, player1_points, player2_points)
* `stones` - The stone amount
* `player` - Optional. The player who will be making the turn. By default, it is player 1.
* `player1_points` - Optional. Point count for the first player. By default - 0.
* `player2_points` - Optional. Point count for the second player. By default - 0.

Returns the game state in the corresponding `TFFFRRSSS` game state format.