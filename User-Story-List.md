For Milestone 1, we will be implementing [1](#menu), [4](#board), and starting [5](#move-view), [6](#move-making).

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

* 7 hours + 1 hour for testing

### 1.1 Menu Screen

#### Persona and Action

* As a user I would like to view a menu screen containing a list of options, so that I can select one and be directed accordingly.

#### Acceptance Criteria 

* The menu and its options are displayed.
* The options are selectable and will move to a different screen.

#### Time Estimate

* 1 hour

### 1.2 One Player

#### Persona and Action

* As a user I would like to select the One Player option, so that I can play against an AI.

#### Acceptance Criteria 

* On click, a new game against an AI is displayed.

#### Time Estimate

* 1 hour

### 1.3 Two Player

#### Persona and Action

* As a user I would like to select the Two Plater option, so that I can play against my friends locally.

#### Acceptance Criteria 

* On click, a new game against my friend will be displayed.

#### Time Estimate

* 1 hour

### 1.4 Settings

#### Persona and Action

* As a user I would like to select the Settings, so that I can see a list of settings that can be adjusted according to my preferences.

#### Acceptance Criteria 

* On click, the settings screen is displayed.
* See [Settings](#settings) for more details.

#### Time Estimate

* 1 hour

### 1.5 Scoreboard

#### Persona and Action

* As a user I would like to select the Scoreboard, so that I can see a list of wins against my friends.

#### Acceptance Criteria 

* On click, the scoreboard screen is displayed.
* See [Records](#records) for more details.

#### Time Estimate

* 1 hour

### 1.6 Credits

#### Persona and Action

* As a user I would like to select the Credits, so that I can view the names of the developers who worked tirelessly to make this game.

#### Acceptance Criteria 

* On click, the credit screen is displayed.

#### Time Estimate

* 1 hour

### 1.7 Exiting

#### Persona and Action

* As a user I would like to select the Exit button, so that I can cease playing the game.

#### Acceptance Criteria 

* On click, the game stops running and the user is returned to their home screen.

#### Time Estimate

* 1 hour

***

### <a name="name">2. 2P Mode: Name Entry</a>

#### Persona and Action

* As a pair of players, I want to be able to enter my names before playing a game, so that those names can be displayed during/after the game and I can know who is who.

#### Acceptance Criteria

* A module appears at the start of each game, prompting for two names.
* The entered names appear as labels in the 2P gamemode, designating which side is which.

#### Time Estimate

* 2 hours + 0.5 hours for testing

***

### <a name="time">3. 2P Mode: Time Controls</a>

#### Persona and Action

* As a user, I want to be able to customize and enforce clock controls for my game, so that I can decide to play slower or faster games to my liking.

#### Acceptance Criteria

* A setting within the start menu contains an option to allow the players the ability to set the amount of time allowed for each move.
  Those move times are enforced in the game, and missing a move will result in a randomly executed move.

#### Time Estimate

* 2 hours + 0.5 hours for testing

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

* 7 hours + 2 hours of testing

### 4.1 Board Display

#### Persona and Action

* As a user, I want to see a visual representation of the game board, so that I can see my available options.

#### Acceptance Criteria

* An 8x8 checkerboard is visible on the screen in a checker pattern of black and white

#### Time Estimate

* 2 hours

### 4.2 Piece Display

#### Persona and Action

* As a user, I want to see a visual representation of the pieces on the game board, so that I can see what my current position is as well as my opponent's current position. 

#### Acceptance Criteria

* The current positions of checkers are visible on the board
* There is a colour difference between players (black vs. white)
* There is a distinguishing feature between king and nonkinged pieces (crowned)

#### Time Estimate

* 2 hours

### 4.3 Turn Display

#### Persona and Action 

* As a user, I want to see a visual representation of whose turn it is, so that I know if it is my turn or not.

#### Acceptance Criteria

* The board rotates 180 degrees to display the side of the board of the player whose turn it is currently.
  * i.e. The starting location has white pieces at the bottom for player 1 and black pieces at the bottom for player 2.

#### Time Estimate

* 1 hour

### 4.4 Time Display

#### Persona and Action

* As a user, I want to see a visual representation of how much time remains of my turn, so that I will know how long before my turn ends and will be forced to make a move.

#### Acceptance Criteria

* The time remaining for the current move is displayed on the screen, and counts down gradually.

#### Time Estimate

* 2 hours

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

* 15 hours + 3 hours for testing

###  5.1 Basic Move

#### Persona and Action

* As a user, I want to click on a piece, and be able to move it to a specified location on the board, so that I can move a piece.

#### Acceptance Criteria

* The user must click a piece to select one to move.
* The selected piece must display highlighted squares on the board.
* The user must click a highlighted square to initiate the move.
* The piece will update its position once the move is made.

#### Time Estimate

* 4 hours

### 5.2 Capturing a Single Piece

#### Personal and Action

* As a user I would like to jump over my opponent's piece, so that I can capture it.

#### Acceptance Criteria

* When calculating the list of legal moves, the system will check if the capture is occupied by a piece from the opponent.
* If the colour of the piece is that of the opponent, highlight the square as a valid move.

#### Time Estimates

* 2 hours

### 5.3 Capturing a Multiple Pieces

#### Personal and Action

* As a user, once I capture one piece, if the option is available, I would like to continue to jump over my opponent's pieces until I no longer have the option, so that I can capture as much material as possible from my opponent.

#### Acceptance Criteria

* After capturing one piece, the system will check if there is more material to capture from the opponent. 
* If there is more material to capture, highlight the square as a valid move.
* The system will determine if the piece is capturable by following the acceptance criteria of 5.2

#### Time Estimates

* 2 hours

### 5.4 Preventing Self Captures

#### Personal and Action

* As a user I would like to prevent self jumping or self capture, so that I do not capture my own pieces.

#### Acceptance Criteria

* When calculating the list of legal moves, the system will check if the capture is occupied by a piece from the user.
* If the colour of the piece is the same, do not highlight the square as a valid move.

#### Time Estimates

* 1 hour

### 5.5 Preventing Travel on Occupied Squares

#### Personal and Action

* As a user I would not like to move a piece to a square that is already occupied, so that the rules of checkers are followed correctly.

#### Acceptance Criteria

* When calculating the legal move options, the system will check if the square is occupied or not.
* If a space is occupied, do not highlight the square as a valid move.

#### Time Estimates

* 1 hour

### 5.6 Kinging

#### Personal and Action

* As a user when I reach the opponent's side of the board, the piece that reaches it will become crowned, so that it has access to more legal move options.

#### Acceptance Criteria

* The piece will display a crown above it to visually represent that it has been crowned.
* The piece will gain the ability to move backwards in addition to the other legal moves.

#### Time Estimates

* 4 hours

###  5.7 Cancelling a Move

#### Personal and Action

* As a user I would like to change my mind about which piece to move prior to clicking a highlighted square, so that I can select a different piece to move. 

#### Acceptance Criteria

* The user can click on a different piece and that piece's available moves will be highlighted.
* Clicking on a different piece will unhighlight the squares the original piece displayed.

#### Time Estimates

* 1 hour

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

* 4 hours

###  6.1 Move to Selected Space

#### Personal and Action

* As a user, I would like to move to a selected space on click, so that I can move my pieces into a better position.

#### Acceptance Criteria

* On click, the user's piece will move to the highlighted space.

#### Time Estimates

* 2 hours

###  6.2 Move to Capture Space

#### Personal and Action

* As a user, I would like to move to a selected space on click that will capture my opponent's piece, so that my opponent loses material.

#### Acceptance Criteria

* On click, the user's piece will move to the space behind the opponent's captured piece.
* The opponent's captured piece will disappear from the board view.
* The counter will update to indicate a piece has been captured.

#### Time Estimates

* 2 hours

***

### <a name="summary">7. 2P Mode: Summary Screen</a>

#### Persona and Action

* As a user, I want a game summary screen to appear when the game is over, so that I can get closure about who won or lost.

#### Acceptance Criteria

* At the end of a game (by force ending, natural end) a screen appears displaying the name and colour of the winner, or a message indicating a draw, or a force ended game.
* The screen has an option to return to the title screen that does exactly that when clicked.
* The screen has an option to start another game (rematch) that does exactly that when clicked.

#### Time Estimate

* 4 hours + 1 hour for testing

### 7.1 Menu location and core Usability

#### Persona and Action

* As a user I would like the option on the end screen to restart the game or go to the main menu

#### Acceptance Criteria

* The menu will appear over the game board like a popup, and will have two usable buttons on the bottom of the board that will allow the user to restart the game (With the same settings) or return to the home screen.
* It only appears when the users choose to quit the game or one player wins

#### Time Estimates

* 3 hours

### 7.2 Game Statistics

#### Persona and Action

* As a user I would like to see key statistics about the game that was just played such as the players involved, who one (color), the time it took, and the score for both players

#### Acceptance Criteria

* The final screen includes a banner with who one, the scores, names of players, and the time the game took. This will not be editable by the user and is just a visual aid. 

#### Time Estimates

* 1 hour

***

### <a name="manual-end">8. 2P Mode: Manually End Game</a> 

#### Persona and Action

* As a user, I want to be able to forcefully quit or end a game, so I am not stuck playing a game that is basically over, or a game that I don’t want to finish.

#### Acceptance Criteria

* During an ongoing game (and not afterwards) there is an option on the “Board View” screen to end the game.
* Clicking the button brings up the “Summary Screen”, displaying a special indicating that the game was aborted.
* The player should still have the option to start another game or return to the title screen.

#### Time Estimate

* 2 hours + 1 hour for testing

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

* 6 hours + 3 hours of testing

### 9.1 Leaderboard Display

#### Persona and Action

* As a user, I want to see records of scores, so that I can keep track of my progress.

#### Acceptance Criteria

* A leaderboard screen displays with the names of the players and their number of wins/loses

#### Time Estimate

* 2 hours

### 9.2 Game History Display

#### Persona and Action

* As a user, I want to see records of previous games, so that I can keep track of who won which games.

#### Acceptance Criteria

* A list of games played including the following information
  * Date played
  * Players and their colours
  * Who won

#### Time Estimate

* 2 hours

### 9.3 Update Leaderboard on Game End

#### Persona and Action

* As a user, I want to see the most up to date records of previous games and scores, so that I can keep track of my progress.

#### Acceptance Criteria

* When a game ends, insert another record into the leaderboard history table/db.
* When the user navigates to the leaderboard again, the new record will be displayed in addition to the previous records.

#### Time Estimate

* 2 hours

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

* 4 hours + 1 hour for testing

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

### 11.1 Settings Display

#### Persona and Action

*  As a user, I would like to see all of my game settings within an organized screen and easy to use inputs, so that I know how I can adjust the settings to my liking quickly and easily.

#### Acceptance Criteria

* After the user navigates to this screen, various control inputs that have been clearly labelled will display 
* Types of control inputs may include:
  * Slider bars for sounds
  * Timer input
  * Toggle buttons (enable or disable timer)
  * Buttons

#### Time Estimate

* 2 hours

### 11.2 Timer Control

#### Persona and Action

*  As a user, I want to change the amount of time available for each turn, so that I can create more challenge within the game.

#### Acceptance Criteria

*  A toggle button to enable or disable the timer feature.
* If toggle button enabled then a timer input to easily select the minutes/seconds for each turn is available.
* If toggle button disabled, the timer input is also disabled but visually represented to the user.
* The default time when the toggle button is enabled is 1 minute.

#### Time Estimate

* 1 hour

### 11.3 Music Volume Control

#### Persona and Action

*  As a user, I want to change the volume of the music, so that I can make it as loud or as quiet as I want.

#### Acceptance Criteria

* A slider bar from 0 - 100 is displayed.
* The user can click and drag to adjust the level.
* The user can also enter in a specified value (i.e. 50) and the slider will adjust accordingly.
* The default level is 100.

#### Time Estimate

* 1 hour

### 11.4 SFX Volume Control

#### Persona and Action

*   As a user, I want to change the volume of the SFX, so that I can make it as loud or as quiet as I want.

#### Acceptance Criteria

*  A slider bar from 0 - 100 is displayed.
* The user can click and drag to adjust the level.
* The user can also enter in a specified value (i.e. 50) and the slider will adjust accordingly.
* The default level is 100.

#### Time Estimate

* 1 hour

### 11.5 Record Clear Control

#### Persona and Action

*  As a user, I would like to clear the leaderboard records and game history records, so that I can make room for new records to track my progress.

#### Acceptance Criteria

* A button is  displayed that says 'DELETE RECORDS'
* On click, the table dedicated to storing the record data is cleared.

#### Time Estimate

* 2 hours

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