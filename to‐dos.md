First requirements
- [x] include miniLibx
- [x] include libft
- [x] Red cross button and ESC key closes the window
- [x] Red cross button and ESC key closes the window and quit the program cleanly
- [x] using 4 wall textures (N,S,E,W)
- [x] using two colors for floor and ceiling.
- [x] arrows keys (left and right) let you look left and right in the maze
- [x] WASD keys let you move your POV through the maze
- [x] fix mlx module on GitHub

Reading the file
- [x] format/extension `.cub`
- [x] read info lines
- [x] read map
- [x] spaces ignored

Parsing Map
- [x] inside walls
- [x] only one player
- [x] tests

Game
- [x] Player moves
- [x] Player rotates
- [x] Drawing walls works
- [x] Angle and projection works

### current
SOLVED:
- [X] Player needs to move according to their orientation (now W goes always NORTH)
- [X] Fix 'floating' bug when player encounters wall coners

TO DO:
- [x] Fix textures looking 'glitchy' - patch (cubsize bigger)
- [x] Leaks ???

```
 Invalid read of size 1
==838880==    at 0x403047: check_map_row (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x402FA9: check_map_invalid_chars (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x403704: read_cubfile (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x4025BC: read_cubfile_wrapper (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x402628: main (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==  Address 0x4d598de is 0 bytes after a block of size 30 alloc'd
==838880==    at 0x4848899: malloc (in /usr/libexec/valgrind/vgpreload_memcheck-amd64-linux.so)
==838880==    by 0x406AE3: ft_calloc (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x406A56: ft_strdup (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x403894: save_mapline (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x4036D9: read_cubfile (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x4025BC: read_cubfile_wrapper (in /home/msoriano/Desktop/Cub3d/cub3D)
==838880==    by 0x402628: main (in /home/msoriano/Desktop/Cub3d/cub3D)
```
- [x] segfault - whenever xpm textures on maps have different sizes


- [x] segfault - te acercas a una pared y empiezas a girar 
(este hay que seguir comprobandolo pero ya no pasa) !!
- [x] segfault - whenever xpm textures ARE NOT 128x128 (smallers sizes also work without crashes)
- [x] segfault - whenever xpm textures have more than 1 chars per pixel


out of range error:
```c1r11s2% valgrind ./cub3D maps/Woods.cub
==1771044== Memcheck, a memory error detector
==1771044== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==1771044== Using Valgrind-3.18.1 and LibVEX; rerun with -h for copyright info
==1771044== Command: ./cub3D maps/Woods.cub
==1771044== 
==1771044== Invalid read of size 1
==1771044==    at 0x402DCE: assign_color (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x402ED5: read_pixel_from_image (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x404D69: draw_proj_slice (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x404EE5: draw_game_on_img (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x404F73: draw_game (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x4029E8: key_press_hndlr (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x409715: mlx_loop (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x402694: main (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==  Address 0x5b18c24 is not stack'd, malloc'd or (recently) free'd
==1771044== 
==1771044== 
==1771044== Process terminating with default action of signal 11 (SIGSEGV)
==1771044==  Access not within mapped region at address 0x5B18C24
==1771044==    at 0x402DCE: assign_color (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x402ED5: read_pixel_from_image (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x404D69: draw_proj_slice (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x404EE5: draw_game_on_img (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x404F73: draw_game (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x4029E8: key_press_hndlr (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x409715: mlx_loop (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==    by 0x402694: main (in /home/msoriano/Desktop/Cub3d/cub3D)
==1771044==  If you believe this happened as a result of a stack
==1771044==  overflow in your program's main thread (unlikely but
==1771044==  possible), you can try to increase the size of the
==1771044==  main thread stack using the --main-stacksize= flag.
==1771044==  The main thread stack size used in this run was 8388608.
==1771044== 
==1771044== HEAP SUMMARY:
==1771044==     in use at exit: 113,080 bytes in 167 blocks
==1771044==   total heap usage: 2,242 allocs, 2,075 frees, 1,229,994 bytes allocated
==1771044== 
==1771044== LEAK SUMMARY:
==1771044==    definitely lost: 0 bytes in 0 blocks
==1771044==    indirectly lost: 0 bytes in 0 blocks
==1771044==      possibly lost: 0 bytes in 0 blocks
==1771044==    still reachable: 113,080 bytes in 167 blocks
==1771044==         suppressed: 0 bytes in 0 blocks
==1771044== Rerun with --leak-check=full to see details of leaked memory
==1771044== 
==1771044== For lists of detected and suppressed errors, rerun with: -s
==1771044== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 1 from 1)
zsh: segmentation fault (core dumped)  valgrind ./cub3D maps/Woods.cub
```

BONUS:
- [ ] Animated sprite 
- [ ] Rotate the point of view with the mouse


EXTRAS: (Crazy ideas)
- Change character: changes height, Sprite and power
- Glass cubes as part of the map
- Shadow raycast ????

Colors in console: [here](https://github.com/mcombeau/Cpp_Modules/blob/main/cpp04/ex03/includes/Colors.h)