# Welcome to the VenatorMali_Game wiki!
## Classes, managers and systems
### Game Managers:
* Game Engine / Game Manager (Core loop)
* Input Manager
* Physics Manager
* Scene Manager
* Event Manager
* Save Manager
* Camera Manager
* UI Manager
* Audio Manager
* Resource Manager

### Game Systems:
* Health System
* Inventory System
* AI Controller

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
6. If not paused, the engine will update the screen/draw <---- Temp until renderer/level manager is implemented