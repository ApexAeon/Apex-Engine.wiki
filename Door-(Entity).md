Not what you were looking for? Try [Door (Disambiguation)](https://github.com/ApexAeon/Aeon2DEngine/wiki/Door-(Disambiguation))
# Door (Entity)
## Description
A door is an entity with a position and also a dposition to determine the size and shape, that upon contact with the player, loads another level and/or the player at a specified position.
## Example
{"type":"door",
"posdict":{"x":240,"y":0,"z":-30},
"dposdict":{"x":260,"y":50,"z":-26},
"exitlvl":"c01b",
"exitposdict":{"x":140,"y":0,"z":95}} 

"type" tells the entity iterator to run code for a door entity.
"posdict" contains the x,y,z values for one vertex of the door, and "dposdict" contains x, y, and z values for the opposite vertex. "exitlvl" contains the name of the map that will be loaded and "exitposdict" contains x, y, and z values for where the player will spawn in that level. Note that doors can be used as "portals" to take the player to different positions in the same level, however, this is advised against as it will reset and reload the entire level.   