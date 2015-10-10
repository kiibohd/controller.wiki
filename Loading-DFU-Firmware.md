This wiki describes how to load the kiibohd firmware using various OSs.
In each case there is some setup required.
Some OSs are friendlier than others to setup.

* [Windows](#Windows)
* [Mac OSX](#Mac OSX)
* [Linux](#Linux)
* [Other](#Other)


# Windows

## First Time - Driver Installation

**REQUIRED FILES:**
* Windows DFU loader utility [kii-dfu](https://s3.amazonaws.com/configurator-assets/kii-dfu_win-0.2e.zip) (source          code is also available [here](https://github.com/kiibohd/kii-dfu) and [here](http://dfu-util.sourceforge.net)).
* Zadig USB Driver - (http://zadig.akeo.ie/)

**INSTRUCTIONS:**
* Plug in keyboard.
* Enter DFU Flash Mode (e.g. press flash button), the debug led will turn on.
* Install the Zadig USB Driver - Make sure to select `WinUSB` and `Kiibohd DFU Bootloader`.

![](https://i.imgur.com/2j6hcOi.jpg)

* Download and install the Windows DFU loader utility [kii-dfu](https://s3.amazonaws.com/configurator-assets/kii-dfu_win-0.2e.zip) (source code is also available [here](https://github.com/kiibohd/kii-dfu) and [here](http://dfu-util.sourceforge.net)).


## Loading Firmware

* Plug in the keyboard.
* Enter DFU Flash Mode (e.g. press flash button), the debug led will turn on.
* Run the kii-dfu program.
* Click `List Devices` to see if you were successful installing the driver.


**Failure** - If you see `Return Code 0`, but no message saying `serial="XXXX"`.

![](https://i.imgur.com/D3QzaKs.png)


**Success** - If you see `Return Code 0` and a serial number.

![](https://i.imgur.com/tvVYh73.png)


* Select the `.dfu.bin` file that you generated (either from the [configurator](http://configurator.input.club) or compiling yourself). 

![](https://i.imgur.com/agvPPYk.png)


* Click `Flash`

**Failure** - Debug led stays on or turn back on. Usually a bad firmware image.

**Success** - Debug led turns off.

* Keyboard is ready!


# Mac OSX

* Open a terminal
* May require root permissions
* Using macports (recommended) or brew to install dfu-util (brew install dfu-util or port install dfu-util and port install libusb)
* Enter DFU Flash Mode (e.g. press flash button), the debug led will turn on.
* Flash using `dfu-util -D <.dfu.bin>`
* Debug led will turn off
* Keyboard is ready!


# Linux

Unfortunately/fortunately, there are a large number of Linux distributions.
Below is the currently list of tested Linux distributions.
If you know how to successfully load firmware on another distribution, please add it here :D 
In general it should be as simple as installing `dfu-util`.

* Plug in keyboard
* Open a terminal
* May require root permissions
* Install dfu-util package (see distro section below)
* Enter DFU Flash Mode (e.g. press flash button), the debug led will turn on.
* Flash using `dfu-util -D <.dfu.bin>`
* Debug led will turn off
* Keyboard is ready!


## Ubuntu / Debian

```bash
sudo apt-get install dfu-util
```


## Arch Linux

```bash
sudo pacman -Sy dfu-util
```


## Fedora

```bash
sudo yum install dfu-util
```


## OpenSuse

```bash
sudo zypper install dfu-util
```


# Other

Loading DFU firmware from other OSs has not been tested.
In most cases however as long as there is dfu-util available for your platform it should be possible.
If you are successful, please add it here :D 