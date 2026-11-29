# Othello

Jaydon Reap and Mike Litvin built this C++ terminal game around the part of Othello that makes each move interesting. One disc can change the color of an entire line if it traps the opponent's pieces against another disc of its own color. The game prints an eight-by-eight board after each turn so you can follow those changes square by square.

The opening board has four occupied squares, with B and O on opposite diagonals at the center. The rest are dashes. Reading a turn means finding a row, column, or diagonal where an unbroken run of the other color can be bracketed. The two coordinates you type select only the new disc. The program figures out which existing discs change color.

![Terminal output showing the human choosing column 4 and row 2, with three B discs aligned vertically afterward](docs/images/turn.png)

*B plays column 4, row 2. The O at (4, 3) is now between two B discs and flips, forming the vertical line of three.*

## Reading the opening move

Read the column numbers across the top and the row numbers down the side. On the original board, column 4 has an O at row 3 and a B at row 4. If B moves first and chooses column 4, row 2, the new B closes the other end of that vertical line. The O at row 3 changes into a B. The board now contains four B discs and one O. A blank gap between the discs would break the capture. A move can also capture on several lines at once.

Choosing an occupied square asks the human for new coordinates. A different case is an empty square that closes no line. The game prints `Player forfeits turn`, leaves the square empty, and gives the other player a turn. After every turn the terminal prints the entire board again. The final count awards one point for each disc of a player's color, no matter when it was first placed. [Board initialization, moves, and scoring](Othello.cpp)

## The board and the computer player

[Othello.cpp](Othello.cpp) searches outward from a move in eight directions. Under Othello rules, a friendly disc closes a line of opposing discs. This implementation stops scanning when it reaches row or column zero, so it misses some captures along those edges. To choose a move, the computer scores the immediate flips, takes a highest-scoring position and breaks ties at random. It only evaluates the current turn. Its search includes occupied squares, which can lead it to overwrite a disc.

[Player.cpp](Player.cpp) supplies the player objects. [main.cpp](main.cpp) constructs games for two people, one person against the computer, and two computers. The active call starts the second game with human `b1` as B and `comp1` as O. The starting player is random. After 61 turns the program counts the board and announces a winner or draw.

The move checker uses the same directional walk in two ways. It can count the discs a candidate would turn without changing the board, which is what the computer needs when comparing squares. For a chosen move it scans each successful direction again and flips those discs. This is also why the computer values a large immediate capture over a move that might be stronger several turns later. The runner counts turns even when a human forfeits, so the final score can be calculated with empty squares still on the board. [Board and player interface](Othello.hpp)

## How the game can finish with open squares

In one run of the compiled game, the human supplied in-range coordinates in row order. Many empty choices bracketed nothing, so those turns passed to O without placing a B. The computer could still flip discs on a later turn while captures remained. The final board contained seven O discs and no B discs. Fifty-seven squares were still open when the program announced the result.

![Final terminal board with seven O discs and the printed result Player 2 won with 7 versus 0](docs/images/final-score.png)

*The last board and score from that run. The reported score counts the discs on the board, including pieces that changed color.*

To follow what happened, compare a forfeit with the next printed board. For an empty square with no capture, that square stays a dash and the turn counter moves on. For a capture, look outward from the new disc until a friendly disc closes the line. The intervening discs change to the mover's color. The runner stops at its 61-turn limit, even if neither player fills the board. Scanning all 64 squares at that point explains both the seven-point score and the many unused cells. Random opening order and computer tie choices can give a different final position on another run. [Move validation, turn counter and score](Othello.cpp)

## Playing a turn

Compile with `g++ -std=c++11 main.cpp Othello.cpp Player.cpp -o othello` and start the executable. Enter the column first and the row second, using 0 through 7. A dash marks an empty square. An occupied square prompts again, while an empty square that flips nothing costs a turn.
