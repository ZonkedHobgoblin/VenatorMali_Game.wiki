# Level Manager
### Primary Jobs of the level manager are to:
* Parse map data (JSON or anything to do with Tiled, I'll look into it)
* Spawn/instantiating entities (From the map data), like game objects, the player, enemies
* Tracking the state of the level (So like if the goal has been achieved for that level, from all enemies killed to getting the exit)
* Transitioning levels (Signal the scene manager to start up the managers again into a new level)
* Pass collision data and objects in level to scene manager, for that to be further passed onto physics manager
* Passes relevant rendering info to the scene manager, to then be passed to the renderer (Also, for passing to scene manager we can do methods/functions that return the relevant info, and call them in scene manager)

## Handling rendering
### Should handle rendering by
* Tile Layers (from our tiled level), hand off our tile coords and which tile it is, maybe an array of dicts that are tile name/id and coord, to the scene manager

## Working with other managers
* Resource coordination: Read map metadata, determine required tilesets and assets, instruct the Resource Manager to load them
* Camera limits: Figure out the maximum width and height of the map and passes the boundaries to the Camera Manager
* Audio initialization: Pass the level specific background music and ambient sounds to the Audio Manager
* Trigger zones: Tiled layers for triggers, if player is in tile, trigger an event on the event manager
* Navigation: Processes walkable tiles or collision to be passed to the scene man for AI Controllers

## Lifecycle & Cleanup
* Level reset: Safely destroy all level specific entities, clear collision, etc before signalling the Scene Manager to load the next environment
* Spawn & Checkpoint Handling: Parse initial spawn points and level checkpoints, sending the spawn coordinates to the Scene/Save Managers