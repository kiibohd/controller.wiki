For a complete reference, please read the kll spec pdf, downloadable [here](https://input.club/kll).

Version 0.3d is the current one.

This here is just a short practical guide. These topics are the advanced features of the software.


# Macros

# Sequences

# Layouts
As we know the base layout is defined in defaultMap.kll.
We need a key binding that will let us use a new 2nd layout.
To add it, put 2 lines in defaultMap.kll, for example:
```
S0xF1 : U"Function1"
"Function1" : layerLock(1);
```
I'm assuming that scan code 0xF1 will be the key for this.

To have a 2nd layer we need a new file, let's name it layer2.kll.
There can be many such layers, and they are named PartialMaps.
We need to include them in setup, if you use a bash file search the line with PartialMaps and use our new file layer2.kll, so finally:
```
PartialMaps[1]="layer2"
```
If you use a define for CMake or edit CMakeLists.txt search for PartialMaps parameter.


# Capabilities

**TODO**

in defaultMap.kll
```
action1 => CustomAction_usbCode_capability( usbCode : 1 );  # Single 8-bit argument
```
use example, in another kll
```
U"A" : action1(0x04);
```
