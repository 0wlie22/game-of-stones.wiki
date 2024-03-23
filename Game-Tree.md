# Game state overview
Game states are described as a 9-digit number in a format `TFFFRRSSS`, where:
* `T` - Describes which player is taking a turn (1 or 2).
* `FFF` - Describes the point count of the first player (009 if the player has 9 points).
* `RR` - Describes the remaining amount of stones on the table.
* `SSS` - Describes the point count of the second player (009 if the player has 9 points).

This means the game is limited to a maximum score of 999 (the maximum score achieved under regular conditions is 82) and a maximum stone count that can be played to 99.
***

# Class GameTree
This class provides tree data and associated methods.

Tree data is stored in an irregular 2d array where each level contains the associated game states.

(Yes, the class is just to store an array)

## Methods
### __init__(self, starting_state, height)
* `starting_state` - Initial game state
* `height` - Optional. Generates the tree to a certain height. By default generates a full tree.

Constructor for the game tree.

### find_parent(game_state)
* `game_state` - The game state for which to find respective parent states

Returns an array of parents for the game state. If none are found, the result array will be empty.

### find_children(game_state)
* `game_state` - The game state for which to find respective child states

Returns an array of children for the game state. If bound by game rules, the result array will be empty.

### get_level(level)
* `level` - index of a level in the tree

Returns the game states associated with the specified level.

## Additional methods
`tree_utils.py` contains functions for tree methods and additional methods.

### generate_game_state(stones, player, player1_points, player2_points)
* `stones` - The stone amount
* `player` - Optional. The player who will be making the turn. By default, it is player 1.
* `player1_points` - Optional. Point count for the first player. By default - 0.
* `player2_points` - Optional. Point count for the second player. By default - 0.

Returns the game state in the corresponding `TFFFRRSSS` game state format.

### get_player_points(game_state, player)
* `game_state` - Current game state
* `player` - Player whose points to get

Returns the point count of the selected player.

### get_stones(game_state)
* `game_state` - Current game state

Returns the remaining stone count.

### get_player(game_state)
* `game_state` - Current game state

Returns which player is currently taking their turn.

### take_stones(game_state, stone_count)
* `game_state` - Current game state
* `stone_count` - Amount of stones to take

Returns the next game state according to the amount of stones taken.

### undo_take_stones(game_state, stoneCount)
* `game_state` - Current game state
* `stone_count` - Amount of stones to return

Returns the previous game state according to the number of stones to return.

# Experimental class GameState
This class aims to provide a simplified way to traverse the game tree.

## Methods
### __init__(self, state)
* `state` - Current game state

A simple constructor.

### take(count)
* `count` - The amount of stones to take.

Changes the state within the `GameState` class to the next state according to the stones taken.

### undo_move()

Reverses the previous take action. This can be repeated back to the initial state.

### next_turns(turns):

* `turns` - Optional. Generates and returns the game state tree up to a specified height. If not specified, generates a complete tree by default.

### print_state(self):

Prints out the current state. (Debug purposes)