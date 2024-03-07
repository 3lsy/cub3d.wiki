All the necessary calculations to translate the perspective of the player into a matrix of pixels aka. image.

The height of the cube that the player sees is inversely proportional to the distance between the player and the wall.
The bigger the distance, the smaller the point of the wall.

That means is a division.
(Height / distance between wall) * k
Then straighten with the cosen.

![image](https://github.com/3lsy/cub3d/assets/107457733/a5ba8fe6-3f74-4451-accd-976eb75fcd44)

Let's say that the side AB = `x` and AC = `y`, then we have the **hypotenuse step sizes** as follow:

```math
S_{x} = \sqrt{1^{2}+(\frac{y}{x})^{2}}
```

```math
S_{y} = \sqrt{(\frac{x}{y})^{2}+1^{2}}
```