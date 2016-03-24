For a complete reference, please read the kll spec pdf, downloadable [here](https://input.club/kll).

Version 0.3d is the current one.

This here is just a short practical guide. These topics are the advanced features of the software.


# Macros
Macros let you execute a combination of keys. For example Ctrl-C or Alt-F5 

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

You can have a lot of layers this way. But the number of "Function" keys is limited to 16.

So for example having a 3rd layer you would have a new file layer3.kll and define
```
PartialMaps[2]="layer3"
```
and then have a binding to 
```
S0xF2 : U"Function2"
"Function2" : layerLock(2);
```
and so on.

Layer numbers start from 0. But 0 is the default layer from defaultMap.kll which is the fall back layer if a key is not redefined in any later file like layer2.kll.

There are other possible Function1 key **behaviours**:
* layerLock(1) - this will act as a toggle. first press will turn on 2nd layer 
* 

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
