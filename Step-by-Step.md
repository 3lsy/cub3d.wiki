## To do list for cub3d
- [ ] Verify the correct number of arguments of the program:
```bash
./cub3d <map_name>.cub
```
- [ ] Verify the correct name of the file: *.cub
- [ ] Verify that the file is a file and that it can be read

### Checking the content of the configuration file
***

- [ ] Ignore the empty lines in the file (there shouldn't be any empty lines between the map content)
- [ ] The "wall texture" and "floor and ceiling colors" components can be in any order. Just respect that the map content is always last in the file. 

#### Wall texture syntax
> More details [here](https://github.com/3lsy/cub3d/wiki/Architecture-of-the-project#wall-syntax)
- [ ] Verify that the identifiers are correct
- [ ] Verify the correct syntax of the wall textures:
```
<id> <./path_to_the_texture>
```
- [ ] Verify if the path_to_the_texture is valid

#### Floor and ceiling colors syntax 
> More details [here](https://github.com/3lsy/cub3d/wiki/Architecture-of-the-project#floor-and-ceiling-syntax)
- [ ] Verify that the identifiers are correct
- [ ] Verify the correct syntax of the floor and ceiling colors:
```
<id> <[0,255],[0,255],[0,255]>
```
- [ ] Verify that the numbers of the colors are correct

#### Map syntax
> More details [here](https://github.com/3lsy/cub3d/wiki/Architecture-of-the-project#map-syntax)
- [ ] Verify that there are only 6 possible characters in the lexic of the map: `0`, `1`, `N`, `S`, `E`, `W`
- [ ] Verify that there is **only one** of these characters in the map: `N`, `S`, `E`, `W`
- [ ] Verify with an algorithm that the map is closed/surrounded by walls ( `1` )
- [ ] Return **Error\n** and a **proper error message** in case of ANY misconfiguration.

#### Retrieving content of the configuration file
If everything is correct after the previous evaluation, we can proceed:
- [ ] Save the information of the configuration file in the structures

### Graphical part
***

- [X] Initialize graphics
- [ ] Calculate the image of the perspective of the player in the maze
- [ ] Display image
- [ ] Handle user events
- [ ] Translate the event to the proper perspective calculations of the player
- [ ] Display the new perspective with an image
- [ ] Repeat until the user exits
- [X] Free everything and call the destructor