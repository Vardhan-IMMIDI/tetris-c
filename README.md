# Tetris
---
### Hello World!
I am Vardhan, This is Tetris. My implementation of the classic block game popularized by nintendo, implemented in C.

This has been in the works for a long time. I have meanwhile also implemented a version of teteris in python. Learned a lot and optimized a lot of it and then moved back to completing it.

This is a very crude but heartful implementation. 

I have tried to keep this game as close to the original as possible.

This is for my final project of CS50x.

## Love to @cs50 @dmalan and CS50 team!
  
I use the Rotation system from GB-Tetris from tetris wiki as the reference for rotation.

This has been implemented and tested in Ubuntu and lacks support to run in windows. (macos has not been considered).

#### Video Demo:  <https://youtu.be/7ZwlLr1Vlvo>

### Controls

| Key     | Action                   |
|---------|--------------------------|
| `←` `→` | Move piece left/right    |
| `↑`     | Rotate piece             |
| `↓`     | Soft drop (faster fall)  |
| `P`     | Pause/Unpause game       |
| `Q`     | Quit game                |

### Compile

if you use clang: 

```shell
clang project.c -o project -lncurses
```

if you use gcc: 
```shell
gcc project.c -o project -lncurses
```


### Detailed Description
___

This game is entirely built and contained in one C file `project.c`. This is by design a very cluttered C file with every function and variable. This file contains more than 600 lines of code.

- `runner` is the main orchestrator which run everything and manages everything, what main needs to do is just call it with no argument or return value. 

- `move_block` takes the input if not `ERR` and moves the block left, right, fall faster, or rotate accordingly.

- `gravity` basically makes the block fall from top to bottom, if no obstructions are there, if any obstructions, it signals falirue back to runner which takes it as the block has reached its maximum depth.

- `runner` runs the whole thing based on time intervals for each frame, input and gravity be precisely at exact intervals of time using `tv_usec`

- when `gravity` fails, `runner` deletes the completed rows using ` delete_rows` and then adds a new block to the board using `add_new`

- `add_new` selects a random block to add at a random position in the top and rotates it a random number of times.

- `delete_rows` delets the finished rows and moves the rest of the board down. It also increments the score based on the number of rows deleted each time it was called using a switch case.

- `initialize` starts color, sets up the terminal space with no echo and clears it. It also starts and declares all of the color pairs

- `printer` takes care of printing everything and orchestrates the print seqence and `print_border` function. It calculates the cnter of the terminal anf prints the board there. Each block is made up of "  " two space characters

- `print_border` prints the grey colored border i.e. the bottom floor and the left and right walls. 

- `print_score` prints the current score in each frame.

- `print_final` prints the final score in the center!

- `add_block_to_board` adds the given block to the board with the color and board arguments

- `remove_block_from_board` removes the given block from board.

- `draw_block` prints out the block at the given position and color.

## Rotation
- `rotate_block` orchastrates the rotation into multiple types based on the type of block and return if it is a square block (since square block doesn't change on rotation)

- `rotate_line` checks if the line is vertical or horizontal and rotates it.

- `rotate_everything_else` rotates the rest of the blocks which are in a 3x3 max footprint.

- `block_boundaries` tells the start and end of the block on the board on both axes (height and width)

- `can_place_block` checks if the given block can be placed on the board with no obstructions and problems inside the bounds of the board. 

# This Was CS50!