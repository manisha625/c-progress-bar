# C Terminal Progress Bar

A simple C program that simulates multiple tasks and displays their progress using terminal-based progress bars.

The program visually represents task completion percentages and updates the progress dynamically in the console.

## Features

- Terminal-based progress bar visualization
- Simulates multiple tasks running simultaneously
- Random progress speed for each task
- Dynamic screen refresh for real-time updates
- Displays progress from 0% to 100%

## How It Works

The program creates multiple tasks using a structure. Each task has:
- A unique task ID
- A progress value
- A random step size determining how fast the task progresses

Every second, the program:
1. Updates the progress of each task
2. Clears the terminal screen
3. Prints updated progress bars

The program stops when all tasks reach **100% completion**.

## Technologies Used

- C Programming Language
- Standard Libraries:
  - stdio.h
  - stdlib.h
  - unistd.h
  - time.h

## Compilation

Compile the program using GCC:

```bash
gcc bar.c -o progressbar
