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
- [ ] segfault - te acercas a una pared y empiezas a girar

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

BONUS:
- [ ] Animated sprite 
- [ ] Rotate the point of view with the mouse


EXTRAS: (Crazy ideas)
- Change character: changes height, Sprite and power
- Glass cubes as part of the map
- Shadow raycast ????

Colors in console: [here](https://github.com/mcombeau/Cpp_Modules/blob/main/cpp04/ex03/includes/Colors.h)