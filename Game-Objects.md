Game Objects are the base of all actors/objects in the level, enemies or players or anything.

Each object has an integer ID (object_id)

Objects can have tags, like physics_object or breakable. These can be used to basically pass along any objects of a certain type to a manager or detect if something might be interactable, like how objects with the `physics_object` tag get passed to the physics manager.

Objects contain the following inputs on init:


* `object_id` | Int - Automatically assigned by SceneManager
* `X` and `Y` | Float - Object's position in the level
* `Width` and `Height` | Float - Object's hitbox dimensions
* `z_index` | Int - Objects z-index in the level (Such as background, foreground, etc)