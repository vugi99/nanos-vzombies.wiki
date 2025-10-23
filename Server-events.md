### VZ_PAPUpgradedWeapon()

### VZ_GameStarting()

### VZ_GameStarted()

### VZ_GameEnded(restart_game)
* restart_game : does the game can be restarted at this time

### VZ_GameEnding(restart_game)
* restart_game : does the game can be restarted at this time

### VZ_WaveFinished(wave_nb)
* wave_nb : the wave number that finished

### VZ_DoorOpened(char, door_id)
* char : the character that opened the door
* door_id : the door_id that was opened (MAP_DOORS[door_id])

### VZ_RoomUnlocked(id)
* id : the room id that was unlocked

### VZ_PowerupGrabbed(char, Powerup_ID, Powerup_Name)
* char : The character who grabbed it
* Powerup_ID : the unique powerup id in this game
* Powerup_Name : the powerup name

### VZ_PowerupGrabbed_AfterDestroy(char, Powerup_ID, Powerup_Name)
* char : The character who grabbed it
* Powerup_ID : the unique powerup id in this game
* Powerup_Name : the powerup name

### VZ_CharacterDown(char)
* char : The character who is now down

### VZ_PlayerLeft(ply) - Called after VZ Logic
* ply : The player who left

### VZ_EnemySpawned(char) - Called at the end of the zombie spawn function
* char : The character

### VZ_EnemyDied(char, last_damage_taken, last_bone_damage, damage_type_reason, hit_from_direction, instigator, causer, ...)
* char : The still valid character
* last_damage_taken
* last_bone_damage
* damage_type_reason
* hit_from_direction
* instigator
* causer
* ... : other Death event parameters (if any)

### VZ_PlayerCharacterSpawned(char)
* char : the character that was spawned

### VZ_PlayerJoined(ply, waittostart)
* ply : the player that joined (not a bot)
* waittostart : if more players are waited to start the game (most likely because it's waiting for all players to initialize on package reload)

### VZ_ZombieKill_InstaKill(char, damage, bone, dtype, from_direction, instigator, causer) - Called before the zombie gets killed during instakill
* wiki
* Note that instagator will be "BOT" if it is a bot as i can't pass classes for now

### VZ_EquippedInventorySlot(char, slot)
* char : the character that equipped the slot
* slot : the slot id equipped

### VZ_CheckGameReset() - First called in VZ_Check* events, Return false to reset the game, don't restart a game yet

### VZ_CheckGameRestart() - Second called in VZ_Check* events, Return false to restart the game

### VZ_CheckWaveFinished() - Third called in VZ_Check* events, Return false to finish the wave

### VZ_CanAddWeaponToInventory(char, weapon_name, ammo_bag, equip, ammo_clip, pap, pap_repack_effect) - Return false to prevent weapon to be added in Inventory

### VZ_CharacterThrowGrenade(char, grenade) - Before throwing a grenade, return false to prevent (it will destroy the grenade)