# Terrain Textures:  
Terrain textures consist of a blendmap and 4 template textures.
This way, big map textures can be created without having to stretch textures out over huge planes or having super high quality textures (wich take space and time to load). Instead, 4 template textures are blended together. For every part of the terrain, the terrain renderer checks the rgb values of the blendmap. Based on these values, it blends the textures together. Examples: **Todo**

# Entity Textures:
## Specular Lighning Parameters:  
### shineDamper: `float`
Defines, how smooth the transition between Specular and not specular is.  
Between 0 and 1.
### reflectivity: `float`
Defines, how strong the specular reflection is.  
Betweeen 0 and 1.
## Normal Mapping:  
Textures can have Normal Maps assigned to them.
## Texture Map:
Textures can also be used as Texture Maps, like animated sprites for particles.
