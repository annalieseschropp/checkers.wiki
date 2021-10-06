### Class Breakdown
#### Board Class
* Array of Empty/Occupied spaces
    * 0 - empty
    * 1 - white
    * 2 - black
    * 3 - white king
    * 4 - black king
* State for scores (how many pieces are left before win)
* State for the current move colour
* Visible sprite
* Visible circle for possible moves

#### Piece Class
* Know if they are kinged or not
* Determine legal move* (using legal move class)
* OnClick
* OnMove(start, end) 
* Board coordinate
* Global Coordinates ⇐ ⇒ Board Coordinates
* Visible sprite

#### *Static Class - Legal Move Class
* Generate list of legal moves
    * Input: (BoardState, Position) 
    * Output: (<start vector>, <end vectors>)

* Sound
* Menus


The following class diagrams will illustrate how we plan on implementing our system: