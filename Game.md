# Game

An implementation of the Interface Game (`renderEngine.Game`) is given to the Engine at start of the Game, containing initialization and game code.

It should always implement following methods:
* a constructor:  
The constructor is called for initialization. Everything that is supposed to happen at game start should be located here.
* `public void update()`:  
The update method is called every frame. Continuous actions should be located here.
* `public void exit()`:  
The exit method is called, when the game exits. Saving or similiar actions should be located here.