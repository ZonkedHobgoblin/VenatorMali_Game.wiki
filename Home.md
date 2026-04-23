# VenatorMali_Game wiki
## Classes, managers and systems
### Game Managers:
* Game Engine / Game Manager (Core loop)
* Input Manager
* [Level Manager](https://github.com/ZonkedHobgoblin/VenatorMali_Game/wiki/Level-Manager)
* Physics Manager
* Scene Manager
* Event Manager
* Save Manager
* Camera Manager
* UI Manager
* Audio Manager
* Resource Manager
* Renderer

### Game Systems:
* Health System
* Inventory System
* AI Controller (Base)
* Sprite Handler

### Game Classes:
* [Base Game Object](https://github.com/ZonkedHobgoblin/VenatorMali_Game/wiki/Game-Objects)
* Player class

# How the game logic/structure works
### Start up logic
1. First, main.py will initialize the logging system, then start up the game engine (`GameManager.py`), with a try/except in case of any errors
2. Secondly, the game engine will initialize the Scene Manager, Input Manager, Event Manager and Save Managers
3. After that, it draws the window and gets a reference to the pygame clock - then it starts the core loop

### Core Loop
During the loop, the engine will:
1. Calculate the current DeltaTime
2. Tell the input manager to clear it's current inputs
3. For every pygame event, it checks for any quit events - and ends the loop if detected while setting `running` to `False`
4. In the for each loop, it tells the input manager to update it's input with the passed event
5. It will check if the game is paused, and if so it will not continue past this point <---- Unfinished logic
6. If not paused, the engine will update the screen/draw <---- Temp until renderer is implemented
5. Once pygame event `pygame.QUIT`is called, the loop breaks and `pygame.quit()` is performed, killing the game

## Core Logic - Scripts:
Since we're aiming for a decoupled, OOP oriented architecture for our project, the logic is split up into numerous different managers, but you can find the main logic/initialization and handling of managers in either Game Manager (Our game engine / backend stuff), or Scene Manager (Handles stuff that are purely related to the current scene/level)

* Scene Manager
* Game Manager (Game Engine)