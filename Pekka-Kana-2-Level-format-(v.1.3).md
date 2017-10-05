This page documents the level format of Pekka Kana version 1.3.

**Note:** This document is incomplete, feel free to improve it.

***

    char[4]		Version of the game, should be '1.3'
    char[13]	Tileset filename
	char[13]	Background filename
	char[13]	Music filename
	char[40]	Name of the map
	char[40]	Name of the map author
	
	char[8]		Number of the level in the episode
	char[8]		The weather effect (See: Weather effects)
	char[8]		Time of the level in seconds
	char[8]		Scrolling type of the level (See: Scrolling types)
	char[8]		Background(?) Not sure what this does, I think 4 makes the background dark
	char[8]		Switch 1 time
	char[8]		Switch 2 time
	char[8]		Switch 3 time
	char[8]		Index of the player sprite, in the games sprite list
	
	byte[256 * 224]	background tiles
	byte[256 * 224] foreground tiles
	byte[256 * 224] sprites
	
	char[MAX_PROTOTYPES][13] The names of the sprite in the level (MAX_PROTOTYPES = 100)
	boolean[256 * 224] edges? Not sure what this does

### Weather effects: ###
	Normal		= 0
	Rain		= 1
	Leaves		= 2
	Rain/Leaves	= 3
	Snow		= 4

### Scrolling types: ###
    Static			= 0
    Vertical		= 1
    Horizontal		= 2
    Vertical & Horizontal	= 3