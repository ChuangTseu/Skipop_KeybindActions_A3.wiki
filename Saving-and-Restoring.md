If you use this library in a MP mission, you definitely want to save the modifications made by the user

Imagine how unhappy a user could be if he must spend 5 minutes at each new connection manually restoring its key bindings via the GUI...   

# Available functions

Thankfully, a few functions are dedicated to Saving and Restoring, with more details available in the [API Reference](../wiki/API-Reference) or directly in their source file

* [SKP_KBA_fnc_getUserConfig](../wiki/API-Reference#SKP_KBA_fnc_getUserConfig)

* [SKP_KBA_fnc_setUserConfig](../wiki/API-Reference#SKP_KBA_fnc_setUserConfig)

# Typical workflow

Your typical workflow for saving the users modification to the keybind actions would be as follow :

**When a player leaves the mission :**
```sqf
_userSkpKbaConfigSave = call SKP_KBA_fnc_getUserConfig; // Retrieve the current user config

_userSkpKbaConfigSaveAsStr = str _userSkpKbaConfigSave; // Serialize as string

[..., ..., _userSkpKbaConfigSaveAsStr] spawn myMission_uploadToDatabase; // This is of course a very simplistic example
```

**When a player joins the mission :**
```sqf
// ... Setup SKP_KBA to your mission' needs
// 		...
// 		... Setup some categories ...
// 		... 
// 		... Setup some keybind actions ...
// 		... 

// Restore saved last user config
_userSkpKbaConfigSaveAsStr = [..., ..., ...] call myMission_retrieveFromDatabase;

_userSkpKbaConfigSave = call compile _userSkpKbaConfigSaveAsStr; // Unserialize from string

_userSkpKbaConfigSave call SKP_KBA_fnc_setUserConfig; // Restore the last saved user config

// Commit this so that SPK_KBA works with the updated values	
call SKP_KBA_fnc_commit;
```
