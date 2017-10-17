# Kill (Entity)
## Description
Kill is an entity type that, upon contact with the player, sets gs['isAlive'] to false, resulting in a game over screen next game tick. It has a fixed position and a fixed dposition to determine the range of coordinates the player can touch in order to die. This can be used for things like bottomless pits, lava, etc. and things that should kill instantly and bypass other resistance to death.
## Example
{"type":"kill",
}