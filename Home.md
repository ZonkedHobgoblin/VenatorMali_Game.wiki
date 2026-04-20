# Welcome to the VenatorMali_Game wiki!

## Game Managers:
* Game Engine / Game Manager (Core loop)
* Input Manager
* Physics Manager
* Scene Manager
* Event Manager
* Save Manager
* Camera Manager
* UI Manager
* Audio Manager

## Game Systems:
* Health System
* Inventory System

## Game Classes:
* [Base Game Object](https://github.com/ZonkedHobgoblin/VenatorMali_Game/wiki/Game-Objects)
* Player class

# How the game logic/structure works
### Start up logic
1. First, main.py will initialize the logging system, then start up the game engine (`GameManager.py`), with a try/except in case of any errors
2. Secondly, the game engine will initialize the Scene Manager, Input Manager, Event Manager and Save Managers
3. After that, it draws the window and gets a reference to the pygame clock - then it starts the core loop

### Core Loop
