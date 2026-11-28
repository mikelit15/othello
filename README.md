# Othello

A two-color board, four discs in the middle, and a computer opponent that looks for the biggest immediate flip. This C++ terminal game by Jaydon Reap and Mike Litvin starts you as `b1` (`B`) against `comp1` (`O`). It chooses the starting player at random.

![Terminal output showing the human choosing column 4 and row 2, with three B discs aligned vertically afterward](docs/images/turn.png)

*One turn from a game. Placing B at (4, 2) flips the O directly below it.*

## Build and play

From the repository root, compile the three source files with a C++11 compiler. With GCC on Windows, macOS, or Linux, run:

```sh
g++ -std=c++11 main.cpp Othello.cpp Player.cpp -o othello
```

Start the executable with `./othello` on macOS or Linux, or `.\othello.exe` in PowerShell on Windows.

Read the column numbers across the top and the row numbers down the left. At your prompt, enter the **x coordinate** (column), press Enter, then enter the **y coordinate** (row). Use whole numbers from 0 through 7. A dash marks an empty square.

If you move first, try column **4**, row **2**. The O at (4, 3) lies between that square and your B at (4, 4), so it flips. If the computer opens, check the updated board before choosing your square. Selecting an occupied square repeats the prompt. Selecting an empty square that flips nothing gives up your turn.

## How the opponent plays

[Othello.cpp](Othello.cpp) scans in eight directions and scores candidate positions by how many pieces would flip. The computer favors the largest count and uses randomness to break ties. Its search includes occupied squares, so it can overwrite a disc. After 61 turns the program counts the discs and prints the winner or a draw. The fixed turn count and edge handling differ from tournament Othello.

[main.cpp](main.cpp) starts the one-player game with `game2.playGame()`. It also constructs a two-human game and a computer-versus-computer game for readers who want to try the other constructors.
