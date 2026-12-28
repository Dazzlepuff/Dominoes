# Dominoes

A two-player C++ console game using a double-six set. Both players share a keyboard. Each turn, choose a numbered tile or press `0` to draw. The game checks the open ends of the chain and shows where a tile fits. Empty your hand to win.

## Build on Windows

1. Open [Dominoes.sln](Dominoes.sln) in Visual Studio 2022 with the Desktop development with C++ workload and v143 toolset.
2. Build the solution and start without debugging with **Ctrl+F5**.
3. Follow the turn prompts in the console. The final summary reports unplayed tiles, the draw pile and how many tiles reached the table.

## Follow a turn

[main.cpp](Dominoes/main.cpp) creates a [CDominoGame](Dominoes/CDominoGame.cpp) and calls `startGame()`. The turn handler reads a choice, checks the move and updates the active hand. [CPlayer](Dominoes/CPlayer.cpp) represents a player and [CTable](Dominoes/CTable.cpp) handles the table display.

The [Visual Studio project](Dominoes/Dominoes.vcxproj) lists the source files for this implementation. Use that list when building outside the IDE.

## Author

Owen N. Chilson
