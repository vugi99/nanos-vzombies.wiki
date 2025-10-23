### SpawnPerk(perk_name, location, rotation)
* perk_name : the perk name (key of PERKS_CONFIG)
#### Returns the StaticMesh (Destroyed when the game is finished)

### RoundFinished(reset_all, restart_game, ply_left) - Advanced, be careful
* reset_all : reset the game
* restart_game : restart the game
* ply_left : the player who left if there is one
#### Returns nil

### CheckRoundFinished(reset_all, restart_game, ply_left) - Checks if the round finished then calls RoundFinished
* reset_all : reset the game
* restart_game : restart the game
* ply_left : the player who left if there is one
#### Returns true when RoundFinished called

### Buy(ply, price)
* ply : the player that purchase
* price : for the price
#### Returns true on success

### AddMoney(ply, added, only_money)
* ply : the player to add money to
* added : added money
* only_money : if it prevents adding xp or score
#### Returns true on success

### DisableRoomSpawns(id)
* id : Number of the room

### EnableRoomSpawns(id)
* id : Number of the room

### RespawnEnemy(enemy)
* enemy : Enemy character

### SetCharacterNotTargeted(char, enable) - used to prevent enemies from targetting a specific character
* char : character to enable on
* enable : enabled or disable

### PlayerCharacterDie(char, force_die) - players dies (not down, directly dies)
* char : the character to destroy
* force_die : ignores any revive attempt occuring on him