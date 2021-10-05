For Milestone 1, we will be implementing [4](#board), [5](#move-view), and [6](#move-making).

### Table of Contents
1. [Title Screen](#menu)
2. [2P Mode: Name Entry](#name)
3. [2P Mode: Time Controls](#time)
4. [2P Mode: Board View](#board)
5. [2P Mode: Move View](#move-view)
6. [2P Mode: Move Making](#move-making)
7. [2P Mode: Summary Screen](#summary)
8. [2P Mode: Manually End Game](#manual-end)
9. [Game Records](#records)
10. [Sound Features](#sound)
11. [Settings](#settings)
12. [1P Mode: AI Opponent](#ai)

***

### <a name="menu">1. Title Screen</a>
#### Persona and Action
* As a player, I want to see a title screen when I start the game, so that
    * I know I’ve booted the game
    * I have a familiar place to access game functionality
    * I can exit the game by clicking a button.

#### Acceptance Criteria
* A title screen with the game’s name shows automatically upon launching the game  (ie. no user input after initial launch).
* The title screen has a list with the following clickable options. The endpoints of the options need not be complete, but clicking should at least lead to a placeholder screen or gamestate.
* Starting a 1 player game
* Starting a 2 player game
* Adjusting settings
* Quitting the game
* When clicked, the “Quit Game” option cleanly quits and closes the game

#### Time Estimate
* TBD

***

### <a name="name">2. 2P Mode: Name Entry</a>
#### Persona and Action
* As a pair of players, I want to be able to enter my names before playing a game, so that those names can be displayed during/after the game and I can know who is who.

#### Acceptance Criteria
* A module appears at the start of each game, prompting for two names.
* The entered names appear as labels in the 2P gamemode, designating which side is which.

#### Time Estimate
* TBD

***

### <a name="time">3. 2P Mode: Time Controls</a>
#### Persona and Action
* As a user, I want to be able to customize and enforce clock controls for my game, so that I can decide to play slower or faster games to my liking.

#### Acceptance Criteria
* A setting within the start menu contains an option to allow the players the ability to set the amount of time allowed for each move.
Those move times are enforced in the game, and missing a move will result in a randomly executed move.

#### Time Estimate
* TBD

***

### <a name="board">4. 2P Mode: Board View</a>
#### Persona and Action
* As a user, I want to see a visual representation of the current board, including time remaining, which side is to move, and the positions of the checkers, so that I know what is happening in the game.

#### Acceptance Criteria
* The board rotates 180 degrees to indicate whose turn it is.
* The time remaining for the current move is displayed on the screen, and counts down gradually.
* An 8x8 checkerboard is visible on the screen.
* The current positions of checkers can be seen on the board, distinguishing between black/not-black and king/not-king checkers
* The checker positions are updated every time a move is made

#### Time Estimate
* TBD

***

### <a name="move-view">5. 2P Mode: Move View</a>
#### Persona and Action
* As a user, I want to click on a piece and see the legal moves it can make, so that I know what my options are and can choose one of them later.

#### Acceptance Criteria
* Only pieces belonging to the to-move side can be clicked.
* Symbols appear on all of the legal squares that the clicked piece can move to. This includes:
    * Captures.
    * Not capturing your own pieces.
    * Not travelling onto occupied squares.
    * Kinging upon reaching the end of the board.
    * Clicking the piece again deselects it and hides the possible moves.

#### Time Estimate
* TBD

***

### <a name="move-making">6. 2P Mode: Move Making</a>
#### Persona and Action
* As a user, I want to make legal checkers moves so that I can play a complete game of checkers.

#### Acceptance Criteria
* (See “[Move View](#move-view)”) Clicking on a symbol representing a possible move for the current piece, the piece performs that move. Performing the move includes:
    * Moving the selected piece to the selected square
    * Removing any captured pieces
    * Changing a non-king to a king upon reaching the end of the board
    * Updating the side-to-move and rotating the board (if needed)
* If an additional move can be made afterwards (double hop), then another set of symbols appears with the possible moves. Clicking on the piece again ends the move without doing any more hops.
* When there are no legal moves left, the game ends.

#### Time Estimate
* TBD

***

### <a name="summary">7. 2P Mode: Summary Screen</a>
#### Persona and Action
* As a user, I want a game summary screen to appear when the game is over, so that I can get closure about who won or lost.

#### Acceptance Criteria
* At the end of a game (by force ending, natural end) a screen appears displaying the name and colour of the winner, or a message indicating a draw, or a force ended game.
* The screen has an option to return to the title screen that does exactly that when clicked.
* The screen has an option to start another game (rematch) that does exactly that when clicked.

#### Time Estimate
* TBD

***

### <a name="manual-end">8. 2P Mode: Manually End Game</a>
#### Persona and Action
* As a user, I want to be able to forcefully quit or end a game, so I am not stuck playing a game that is basically over, or a game that I don’t want to finish.

#### Acceptance Criteria
* During an ongoing game (and not afterwards) there is an option on the “Board View” screen to end the game.
* Clicking the button brings up the “Summary Screen”, displaying a special indicating that the game was aborted.
* The player should still have the option to start another game or return to the title screen.
* The player should have the option to change the settings (i.e. music/sound) from this screen (See ‘[Settings](#settings)’).

#### Time Estimate
* TBD

***

### <a name="records">9. Game Records</a>
#### Persona and Action
* As a user, I want to see records of previous games and scores, so that I can keep track of my progress.

#### Acceptance Criteria
* Clicking the “Records” option on the title screen takes the user to a records display screen
* The Screen displays the following:
    * A leaderboard with the names of players and their number of wins/losses
    * A list of games played, including:
    * Date played
    * Players and their sides
    * The result of the game
    * The records update every time a game is completed.

#### Time Estimate
* TBD

***

### <a name="sound">10. Sound Features</a>
#### Persona and Action
* As a user, I want music and sound effects to play during my checkers game to enhance immersion.

#### Acceptance Criteria
* A sound effect is present for each of the following actions:
    * Clicking a menu option
    * Moving a piece
    * Capturing a piece
    * Finishing a game
* At least one music track is present, and plays continuously (or else there are multiple, and they each play one at a time depending on the current game state).

#### Time Estimate
* TBD

***
 
### <a name="settings">11. Settings</a>
#### Persona and Action
* As a User, I want to adjust game settings so that I can change the volume or appearance to my liking.

#### Acceptance Criteria
* Clicking the “Settings” option on the title screen takes the user to a records display screen
* The settings screen has the following:
    * The option to adjust time settings (see “Time Controls”)
    * The option to increase or decrease music volume
    * The option to increase or decrease SFX volume
    * The option to clear all game records from before a particular date

#### Time Estimate
* TBD

***

### <a name="ai">12. 1P Mode: AI Opponent</a>
#### Persona and Action
* As a User, I want to start a 1 player game against an AI opponent, so that I can have someone else move and play against me automatically, because I am alone.

#### Acceptance Criteria
* Clicking on the 1P title option executes a process similar to the 2P option.
* The player can make moves just like in 2P mode.
* When it is the other player’s turn to move, the board doesn’t rotate, and a legal move is made automatically for the opponent using AI.
* The opponent is automatically given a name.
* **Optional**: the AI is actually good at the game
    * At the beginning of the game, the player may select a difficulty from level 1-8, where 1 is an easy A.I. opponent, and 8 is the most challenging.
* The AI always makes a move, and never stalls indefinitely.

#### Time Estimate
* TBD