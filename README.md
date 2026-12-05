# Skill Issue

A troll platformer game made in C++ for our 1st Semester Programming Fundamentals project
at FAST NUCES Lahore. The game constantly tries to trick the player and
make fun of them every time they fail.

## Screenshots
![Title screen](Screenshots/title.png)
![Loading screen](Screenshots/loading.png)
![Level 1](Screenshots/level1.png)

## GamePlay
![GamePlay](Gameplay/GamePlay.gif)

## Features
- Title screen with moving clouds and background music
- A fake loading bar that mocks you for waiting (ENTER skips it)
- Level select screen with three levels
- Level 1: a platformer with 3 floors, jumping, gravity, spikes, a fake
  platform that disappears when player approaches it, and a hidden spike that appears when you pass
- Live death counter and timer during the level
- Win screen, plus sound effects and music
- Levels 2 and 3 are joke placeholder screens (bcz we were short on time)

## Controls
- Arrow keys or A / D: move
- Space, W or Up arrow: jump
- ENTER: select / continue
- ESC: go back or exit

## How to run
1. Open `Skill Issue.sln` in Visual Studio (Windows only).
2. Set the configuration to Debug and x64, then press F5.
3. Keep the .wav sound files in the same folder as the program (for sound).
4. Best on a 1920x1080 screen at 100% display scale.
5. If the screen stays black, set Windows' default terminal to
   "Windows Console Host" in Settings. (Important Step)

## Files
- main.cpp: the whole game (screens, Level 1, game loop)
- myconsole.* and mygraphics.*: drawing and keyboard library provided by our TA
- *.wav: sound effects and music
- Skill Issue.sln: the Visual Studio project

## How it works
- The screen is drawn with rectangles and ellipses from the TA's library.
- The game is a loop that reads keys, moves the player with gravity and
  jumping, checks for collisions with floors and spikes, then redraws.
- Drawing is done off-screen first and copied to the window in one go, to
  avoid flickering.
- Floors and spikes are stored in arrays.

## Credits
Idea and design: Muhammad Abdur Rehman (That's Me)
Code: Abdullah Saleem, Ahmad Naveed and Abdur Rehman (Me and my teammates)
Took some help from AI for the graphics library.

## Known limitations
- Designed for a 1920x1080 screen, so other sizes may look off.
- Levels 2 and 3 are not built yet.
