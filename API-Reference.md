
Categories

* [SKP_KBA_fnc_addCategory](../wiki/API-Reference#SKP_KBA_fnc_addCategory)


Keybind Actions

* [SKP_KBA_fnc_categoryAddPressKeybindAction](../wiki/API-Reference#SKP_KBA_fnc_categoryAddPressKeybindAction)
* [SKP_KBA_fnc_categoryAddHoldKeybindAction](../wiki/API-Reference#SKP_KBA_fnc_categoryAddHoldKeybindAction)
* [SKP_KBA_fnc_categoryRemoveKeybindAction](../wiki/API-Reference#SKP_KBA_fnc_categoryRemoveKeybindAction)
* [SKP_KBA_fnc_addInvisiblePressKeybindAction](../wiki/API-Reference#SKP_KBA_fnc_addInvisiblePressKeybindAction)
* [SKP_KBA_fnc_addInvisibleHoldKeybindAction](../wiki/API-Reference#SKP_KBA_fnc_addInvisibleHoldKeybindAction)
* [SKP_KBA_fnc_removeInvisibleKeybindAction](../wiki/API-Reference#SKP_KBA_fnc_removeInvisibleKeybindAction)


Global State

* [SKP_KBA_fnc_commit](../wiki/API-Reference#SKP_KBA_fnc_commit)


Save and Restore

* [SKP_KBA_fnc_getUserConfig](../wiki/API-Reference#SKP_KBA_fnc_getUserConfig)
* [SKP_KBA_fnc_setUserConfig](../wiki/API-Reference#SKP_KBA_fnc_setUserConfig)


GUI Editor

* [SKP_KBA_fnc_openDialog](../wiki/API-Reference#SKP_KBA_fnc_openDialog)


# Categories

<a name="user-content-SKP_KBA_fnc_addCategory" href="#SKP_KBA_fnc_addCategory">**#**</a> **SKP_KBA_fnc_addCategory** :

Creates a category.

```
The function single argument is :
1. STRING : Category name
```
**Example(s) :**
```sqf
"Game" call SKP_KBA_fnc_addCategory;
"Admin" call SKP_KBA_fnc_addCategory;
```

# Keybind Actions

<a name="user-content-SKP_KBA_fnc_categoryAddPressKeybindAction" href="#SKP_KBA_fnc_categoryAddPressKeybindAction">**#**</a> **SKP_KBA_fnc_categoryAddPressKeybindAction** :

Adds a Press keybind action to a category.

```
The function arguments are :
1. STRING : Category name
2. ARRAY : The Press Keybind Action, whose arguments are
	1. STRING : Action Name
	2. ARRAY : Combination (cf. COMBINATION chapter)
	3. CODE or STRING : Code executed upon pressed keybind
	4. BOOLEAN (Optional) : Action locked ? Locks (or not) the action in the GUI so it can be seen but not edited by the user
	5. CODE or STRING (Optional) : Condition that must be true so that the action is triggered
```
**Example(s) :**
```sqf
```

<a name="user-content-SKP_KBA_fnc_categoryAddHoldKeybindAction" href="#SKP_KBA_fnc_categoryAddHoldKeybindAction">**#**</a> **SKP_KBA_fnc_categoryAddHoldKeybindAction** :

Adds a Hold keybind action to a category.

```
The function arguments are :
1. STRING : Category name
2. ARRAY : The Hold Keybind Action, whose arguments are
	1. STRING : Action Name
	2. ARRAY : Combination (cf. COMBINATION chapter)
	3. CODE or STRING : Code executed upon keybind hold started
	4. CODE or STRING : Code executed upon keybind hold ended
	5. BOOLEAN (Optional) : Action locked ? Locks (or not) the action in the GUI so it can be seen but not edited by the user
```
**Example(s) :**
```sqf
```

<a name="user-content-SKP_KBA_fnc_categoryRemoveKeybindAction" href="#SKP_KBA_fnc_categoryRemoveKeybindAction">**#**</a> **SKP_KBA_fnc_categoryRemoveKeybindAction** :

Removes a keybind action (whatever type) from a category.

```
The function arguments are :
1. STRING : Category name
2. STRING : Action name
```
**Example(s) :**
```sqf
```

<a name="user-content-SKP_KBA_fnc_addInvisiblePressKeybindAction" href="#SKP_KBA_fnc_addInvisiblePressKeybindAction">**#**</a> **SKP_KBA_fnc_addInvisiblePressKeybindAction** :

Adds a Press INVISIBLE keybind action.

**Note :** It won't be seen in the GUI. It won't be editable.

```
The function single argument is :
1. ARRAY : The Press Keybind Action, whose arguments are
	1. STRING : Action Name
	2. ARRAY : Combination (cf. COMBINATION chapter)
	3. CODE or STRING : Code executed upon pressed keybind
	4. BOOLEAN (Optional) : Action locked ? Locks (or not) the action in the GUI so it can be seen but not edited by the user
	5. CODE or STRING (Optional) : Condition that must be true so that the action is triggered
```
**Example(s) :**
```sqf
```

<a name="user-content-SKP_KBA_fnc_addInvisibleHoldKeybindAction" href="#SKP_KBA_fnc_addInvisibleHoldKeybindAction">**#**</a> **SKP_KBA_fnc_addInvisibleHoldKeybindAction** :

Adds a Hold INVISIBLE keybind action.

**Note :** It won't be seen in the GUI. It won't be editable.

```
The function single argument is :
1. ARRAY : The Hold Keybind Action, whose arguments are
	1. STRING : Action Name
	2. ARRAY : Combination (cf. COMBINATION chapter)
	3. CODE or STRING : Code executed upon keybind hold started
	4. CODE or STRING : Code executed upon keybind hold ended
	5. BOOLEAN (Optional) : Action locked ? Locks (or not) the action in the GUI so it can be seen but not edited by the user
```
**Example(s) :**
```sqf
```

<a name="user-content-SKP_KBA_fnc_removeInvisibleKeybindAction" href="#SKP_KBA_fnc_removeInvisibleKeybindAction">**#**</a> **SKP_KBA_fnc_removeInvisibleKeybindAction** :

Removes an INVISIBLE keybind action (whatever type).

```
The function single argument is :
1. STRING : Action name
```
**Example(s) :**
```sqf
```

# Global State

<a name="user-content-SKP_KBA_fnc_commit" href="#SKP_KBA_fnc_commit">**#**</a> **SKP_KBA_fnc_commit** :

Commits all the modification made to the various keybind actions (adding, removing, modifying).

**Note :** You ABSOLUTELY MUST call this function after all the keybinds actions have been set up, otherwise the internal detection engine won't have its needed data updated and won't work.

```
The function has no arguments
```
**Example(s) :**
```sqf
// ... 
// ... Setup some categories ...
// ... 
// ... Setup some keybind actions ...
// ... 
// ... Restore saved last user config ...
// ... 

call SKP_KBA_fnc_commit;
```

# Save and Restore

<a name="user-content-SKP_KBA_fnc_getUserConfig" href="#SKP_KBA_fnc_getUserConfig">**#**</a> **SKP_KBA_fnc_getUserConfig** :

Returns the user config for this SKP_KBA session in the form of a single big array.

**Notes :** In case you need to manually modify the returned array (for example, to take account of a changed action name), be aware that this is just a simple key-value pairs array. The Action Name is the KEY and the Key Combo is the VALUE.

```
The function has no arguments
```
**Example(s) :**
```sqf
```

<a name="user-content-SKP_KBA_fnc_setUserConfig" href="#SKP_KBA_fnc_setUserConfig">**#**</a> **SKP_KBA_fnc_setUserConfig** :

Applies the given user config to the currently set keybind actions.

```
The function single argument is :
1. ARRAY : the user config returned by a previous call to SKP_KBA_fnc_getUserConfig
```
**Example(s) :**
```sqf
```

# GUI Editor

<a name="user-content-SKP_KBA_fnc_openDialog" href="#SKP_KBA_fnc_openDialog">**#**</a> **SKP_KBA_fnc_openDialog** :

Opens the GUI Editor as a dialog.

**Notes :** In this Editor, the user can see all visible keybind actions (their name + keys combo) and can edit all editable keybind actions (keys combo only). You would typically use anything from a addAction to a mission UI button, or even a SKP_KBA action, to trigger the opening of this dialog.

```
The function has no arguments
```
**Example(s) :**
```sqf
```