# Setting up
## Clone Github repository

To clone the repository run the following line:
```bash
git clone --recurse-submodules git@github.com:3lsy/cub3d.git
cd cub3d/
```

## Setup miniLibX

From the root of the repository, run:

```bash
sudo apt-get install gcc make xorg libxext-dev libbsd-dev clang
make -C lib/minilibx-linux
sudo cp lib/minilibx-linux/libmlx*.a /usr/local/lib
sudo cp lib/minilibx-linux/mlx.h /usr/local/include
sudo mkdir -p /usr/local/man/man3 && sudo cp lib/minilibx-linux/man/man3/mlx*.3 /usr/local/man/man3
```
## Build cub3d

```bash
make
```

## Run cub3d

```bash
./cub3d <config_file.cub>
```