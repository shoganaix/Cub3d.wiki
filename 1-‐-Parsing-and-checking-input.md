
- [x] check arg : nargs, extension


## read .cub file

A .cub file contains:
- path to north texture (string)
- path to south texture (string)
- path to east texture (string)
- path to west texture (string)
- colour of ceiling (colour)
- colour of floor (colour)
- map string (0/1/space)
- map width
- map height
- character initial position (x, y)
- character initial orientation [N/S/E/W] (char)

Tasks
- [x] load info + checks
- [x] info always comes before map - test
- [x] load map
- [X] map checks
  - [x] valid chars 
    - [x] space, 0, 1, playerChar (only one)
    - [x] only one char representing the player
    - [x] " " with 1s ok, " " with 0 KO 
  - [X] closed map. Surrounded by 1s. - flood fill algo
    - [X] spaces in between not allowed (flood fill?)
    - [X] newlines in between not allowed (flood fill?)
    - [X] spaces outside walls are supported (flood fill?)
