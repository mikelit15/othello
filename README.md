# Othello

Jaydon Reap and Mike Litvin built this C++ terminal game around the part of Othello that makes each move interesting. One disc can change the color of an entire line if it traps the opponent's pieces against another disc of its own color. The game prints an eight-by-eight board after each turn so you can follow those changes square by square.

![Terminal output showing the human choosing column 4 and row 2, with three B discs aligned vertically afterward](docs/images/turn.png)

*B plays column 4, row 2. The O at (4, 3) is now between two B discs and flips, forming the vertical line of three.*

## The board and the computer player

[Othello.cpp](Othello.cpp) searches outward from a move in eight directions. Under Othello rules, a friendly disc closes a line of opposing discs. This implementation stops scanning when it reaches row or column zero, so it misses some captures along those edges. To choose a move, the computer scores the immediate flips, takes a highest-scoring position and breaks ties at random. It only evaluates the current turn. Its search includes occupied squares, which can lead it to overwrite a disc.

[Player.cpp](Player.cpp) supplies the player objects. [main.cpp](main.cpp) constructs games for two people, one person against the computer, and two computers. The active call starts the second game with human `b1` as B and `comp1` as O. The starting player is random. After 61 turns the program counts the board and announces a winner or draw.

## Playing a turn

Compile with `g++ -std=c++11 main.cpp Othello.cpp Player.cpp -o othello` and start the executable. Enter the column first and the row second, using 0 through 7. A dash marks an empty square. An occupied square prompts again, while an empty square that flips nothing costs a turn.
