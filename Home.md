### Welcome to PROJECT ARENA wiki

The purpose of this project is to create 3D game engine in OpenGL. All 'physics' algorithms [collision detection, bullet hit detection, character movement etc.] are built from the scratch. The same is with graphics [the only used library - for now - is OpenGL]. The end goal is to create the set of tools which will allow then for easier game building.

In the same time an FPS game is being created to test the capabilities and optimization of the engine. The goal for this game is to be the classic arena shooter style game [hence the project's name] for now with the singleplayer component only. When the singleplayer part will be done, the project then will be moved to the multiplayer phase [P2P or server based].

#### CURRENT STATE

Things already done in the engine:
- static and dynamic *Character* classes
- *Map* class and basic model
- *Player* class and basic model
- *Bot* class [model is the same as player]
  - basic bot logic [random movement with collision detection]
- *Weapon* class
  - child *Gun* class
- *Physics Module*:
  - main physics [*Game Physics*] - checking all game characters collisions and Y value for position on map [so characters don't fall through map]
  - *Additional Physics* [additional physics models used by a game]
    - *Bullet Collision* - checking all ingame objects for collision with the bullets shot [*static* and *dynamic* versions; static - bullet hit test is performed immediately after the shot; dynamic - bullet trajectory is simulated in time and the hit tests are performed in all consecutive frames]
- basic *GUI*
- basic ingame *Console*

#### CURRENT GOALS

#### SUMMARY





