### ACTUAL GAME ENGINE STATE SUMMARY

#### INGAME CHARACTERS

In the actual state, the game engine allows to add multiple characters to the game world, like:
- playable character [character controlled by the player]
- basic bots [characters controlled by the computer with very basic logic]
- dynamic characters [characters which position, orientation etc. can be changed, but it has to be implemented by the user]
- static characters [static objects which position or orientation can be only specified at the initialization]

#### MAP OBJECT

There's also seperate class for implementing maps for the game. You can load multiple maps at the game initilization but only one will be used as a game map at any given moment [the same is with player's character]. The *Map* object is not neccessary for game to work, you can create the whole game world by only using static and dynamic characters described above. 

#### 3D MODELS

All characters and maps models are specified by the .OBJ file format. At this moment animations and textures are not supported by the engine.

For the tutorial of creating 3D models go to the [WIKI PAGE NAME] part of the wiki.

#### PHYSICS

Engine on default supports only basic collision detection and finding actual Y value for characters position [to prevent dropping under the map].

If you want to add other *Physics Models* to the game you have to create special class which inherits from the *PhysicsModel* class and then register this class in the *PhysicsModule* so it can be proccessed. You can also specify the priority of the physics model, the lower the priority the earlier the execution time.

Actually in the game enigne there's also specified physics model for the bullet hit detection as the additional physics model and is registered in *PhysicsModule* with the lowest priority value of **0**.

### SCREENSHOTS GALLERY

Screenshots representing state of the game form the 06.02.2018:

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/SCREENSHOTS/ARENA%2006.02.2018%2001.png)

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/SCREENSHOTS/ARENA%2006.02.2018%2002.png)

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/SCREENSHOTS/ARENA%2006.02.2018%2003.png)

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/SCREENSHOTS/ARENA%2006.02.2018%2004.png)

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/SCREENSHOTS/ARENA%2006.02.2018%2005.png)

![](https://github.com/MaciejGrudziaz/ARENA/blob/master/SCREENSHOTS/ARENA%2006.02.2018%2006.png)