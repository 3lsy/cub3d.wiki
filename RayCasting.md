All the necessary calculations to translate the perspective of the player into a matrix of pixels aka. image.

The height of the cube that the player sees is inversely proportional to the distance between the player and the wall.
The bigger the distance, the smaller the point of the wall.

That means is a division.
(Height / distance between wall) * k
Then straighten with the cosen.