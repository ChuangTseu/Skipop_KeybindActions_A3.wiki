As you might have guessed already, my lib handles combinations of keys using almost the same representation as found in Arma 3

# Supported keys

Currently, only keyboard keys are supported

More precisely, all keyboard keys supported by Arma 3 should be supported

Double Tap keys are also supported

# Key format/representation

Keys are represented using (almost) the same representation as in Arma 3 : Numbers (SQF type is `SCALAR`)

Each keyboard key has an equivalent DIK code

You can find some documentation on the BIS Community Wiki here : [DIK_KeyCodes](https://community.bistudio.com/wiki/DIK_KeyCodes)

Basically, considering a QWERTY Windows keyboard (which is what DIK codes and thus Arma 3 do) :

	Key A is equal to Hexadecimal 0x1E or Decimal 30
	Key K is equal to Hexadecimal 0x25 or Decimal 37
	Key Numpad 2 is equal to Hexadecimal 0x50 or Decimal 80
	Key Left Windows is equal to Hexadecimal 0xDB or Decimal 219
	...

Also, adding Hexadecimal 0x100 or Decimal 256 to a key make it a double tap key (as in the default Arma 3 keybind Toggle Compass which is 2xK) :

	Key 2xA is equal to Hexadecimal 0x11E (== 0x1E + 1x100) or Decimal 286 (= 30 + 256)
	Key 2xLeft Windows is equal to Hexadecimal 0x1DB (== 0xDB + 1x100) or Decimal 475 (= 219 + 256)
	...
