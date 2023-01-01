### GetENV_Value(key)
* key : The global variable name you want
#### Returns the value in this variable

### SetENV_Value(key, value)
* key : the global variable you want to set
* value : the value of the global variable
#### Returns true on success

### ZDEV_IsModeEnabled(mode)
* mode : the mode at the top of the config file
#### Returns true if this mode is enabled and if dev mode is enabled

### VZ_GetFeatureValue(feature_name, key)
* feature_name : the feature (config file) ex : MysteryBox
* key : the feature key : ex : can_interact
#### Returns the value

### VZ_GetGamemodeConfigValue(key)
* key : The config key in the selected gamemode (sub modes config)
#### Returns the value

### VZ_IsAdmin(ply)
* ply : player to check
#### Returns true if admin