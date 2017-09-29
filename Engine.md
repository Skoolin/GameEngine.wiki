# Engine
The Engine class (renderEngine.Engine) is the main interface class, containing most interfacing methods.

## Interface methods:
### `public static void run(GameStarter starter)`:  
When the run() method is called, OpenGL and the game window are initialized. Also the constructor of Game is called, running your initialization code. From now on, every frame update() is called.  
Parameters:
* starter: `gameObjects.GameStarter`  
The starter contains the method `createGame()`, creating the Game instance. An example of a GameStarter implementation:
    ```java
    public class Starter implements GameStarter {
        @Override
        public Game createGame() {
            return new GameImplementation();
        }
    }
    ```
### `public static void addTerrain(int xTile, int yTile, String blendMap, String backgroundTexture, String rTexture, String gTexture, String bTexture)`:  
Loads in a terrain tile, at position xTile/yTile. The five following strings contain file paths to their respective files.  
Read more about the Texture System here: [Textures](https://github.com/Skoolin/GameEngine/wiki/Textures)  
### `public static void clearTerrain()`:  
deletes all the terrain tiles.
### `public static Entity addStaticEntity(float xPos, float yPos, float zPos, float xRot, float yRot, float zRot, float scale, String objFile, String textureFile, float shineDamper, float reflectivity)`:  
Loads a static 3d model into the game, at specified position, with given rotation and scale.  
Parameters:
* objFile: `String`  
The file path to the obj file
* textureFile: `String`  
The file path to the texture file
* shineDamper, reflectivity: `float`  
Read more about these shader related values here: [Shader Configuration](https://github.com/Skoolin/GameEngine/wiki/Shader-Configuration)  

## Others will be documented as well, but thery follow the same scheme!