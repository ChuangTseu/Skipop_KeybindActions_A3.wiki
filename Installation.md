# Download

Download the latest release on Github [here](../releases/latest) 

# Installation into a mission

Unpack the downloaded archive. This will create a folder named `SkpKbaA3`

Then copy this `SkpKbaA3` folder anywhere into your mission folder

Finally, make the following various modifications to your mission `description.ext`

* Indicate the `SkpKbaA3` folder location relative to your mission folder by defining the `SKP_KBA_PATH` macro

	**Example :**
	```c
	#define SKP_KBA_PATH SkpKbaA3
	// or
	#define SKP_KBA_PATH addons\SkpKbaA3
	// or
	#define SKP_KBA_PATH external\libraries\SkpKbaA3
	// or whatever correspond to your own situation ...
	```

	If your do not define the `SKP_KBA_PATH` macro, then the default path will be assumed, which is `SkpKbaA3` directly at the root of your mission

* **(Optional)** If for some reason you want to disable the library autoinit feature (via the Functions Library), simply define the `SKP_KBA_MANUAL_LIB_INIT` macro

	**Example :**
	```c
	#define SKP_KBA_MANUAL_LIB_INIT 1
	```

	By default, the `SKP_KBA` lib automatically inits itself at mission launch via the attribute preInit = 1 in the SKP_KBA_fnc_initLib function definition
	You might want to avoid this behavior and rather init the library manually in your mission code by running the following code

	```sqf
	call SKP_KBA_fnc_initLib;
	```

* Include the `Config.hpp` file from the `SkpKbaA3` folder into your `description.ext`, AFTER the previous macro(s) definition(s).

	**Example :**
	```c
	#include "SkpKbaA3\Config.hpp"
	```

* Include the `CfgFunctions.hpp` file from the `SkpKbaA3` folder into your `description.ext`, inside your mission CfgFunctions class definition. 

	**Example :**
	```c
	class CfgFunctions
	{
		// ... your others #include(s) and functions definitions

		#include "SkpKbaA3\CfgFunctions.hpp"
	}; 
	```

The `SKP_KBA` lib is now ready for use in your mission. 

Refer to [Usage](../wiki/usage).

