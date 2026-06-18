# Coding Mazes 3D

Coding Mazes 3D is a small Python and Pygame project that turns a maze into a 3D-style AI training playground. It is meant to be easy to run, easy to inspect, and useful for learning how simple reinforcement learning behavior can move through a maze.

The app is built around `ai_maze_3d.py`, which displays the maze, trains an agent with Q-learning-style behavior, and shows the results visually.

## Download and Run

On Windows, you can run the packaged app directly:

```text
dist/ai_maze_3d.exe
```

Double-click the executable to launch it. Python is not required for the packaged version.

## Run from Source

If you want to edit the project or run the Python file directly, use Python 3.12 with Pygame:

```powershell
py -3.12 -m venv .venv312
.\.venv312\Scripts\python.exe -m pip install pygame
.\.venv312\Scripts\python.exe ai_maze_3d.py
```

## Build the Executable

The executable was built with PyInstaller:

```powershell
.\.venv312\Scripts\python.exe -m pip install pyinstaller pygame
.\.venv312\Scripts\python.exe -m PyInstaller --onefile --windowed --clean --name ai_maze_3d ai_maze_3d.py
```

Python 3.12 is recommended because Pygame has reliable Windows wheels for it.

## Notes

This is a learning project rather than a polished commercial game. The focus is on seeing the AI behavior and maze structure clearly, with the code kept approachable enough to experiment with.
