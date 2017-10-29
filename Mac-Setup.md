There are two main package managers for Mac command line programs - ports, and homebrew. Depending on what you have done you may already have one installed and can simply follow that section. If you have neither then I advise you use macports as it has more packages.

### General Requirements

Install git - http://git-scm.com/downloads

Install python 3 (NOT 2) - https://www.python.org/downloads/ (or `brew install python3`)

Install Xcode - https://itunes.apple.com/us/app/xcode/id497799835

Install the Xcode command line tools - https://developer.apple.com/downloads/index.action

Install the ARM Embedded Toolchain - https://launchpad.net/gcc-arm-embedded

Accept the Xcode license by opening it, or running `xcodebuild -license`

Open a terminal for the following steps. Choose either the macports or homebrew section below - not both.

### Homebrew

Install homebrew - http://brew.sh/

In general, install the following packages

    brew install cmake libusb ctags

If you want to build for Teensy 1, Teensy 2, or other AVR based chip, install the following

    brew tap osx-cross/homebrew-avr
    brew update
    brew install avr-binutils avr-gcc avr-libc

If you want to build for Teensy 3, the Infinity Keyboard, or another ARM based chip, install the following

    brew tap PX4/homebrew-px4
    brew update
    brew install gcc-arm-none-eabi dfu-util

Or

    brew tap Caskroom/cask
    brew update
    brew install Caskroom/cask/gcc-arm-embedded dfu-util

### Macports (Not Recommended)

Install macports - https://guide.macports.org/#installing.xcode

Run `sudo port selfupdate` to update the list of port packages

In general, install the following packages

    sudo port install cmake libusb

If you want to build for Teensy 1, Teensy 2, or other AVR based chip, install the following

    sudo port install avr-binutils avr-gcc avr-libc

If you want to build for Teensy 3, the Infinity Keyboard, or another ARM based chip, install the following

    sudo port install arm-none-eabi-binutils arm-none-eabi-gcc dfu-util

If you want to build the bootloader, install the following

    #need to install ruby?    
    sudo gem install serialport

If you don't know what to install, then install everything above. It won't hurt! :D

**NOTE:** The dfu Bootloader will not build correctly with the old version of
arm-none-eabi-gcc that Macports currently has (4.7.3). This is due to a bug
with lto (link time optimizations) which makes the resulting binary too big to
fit on the chip (must be less than 4096 Bytes).

### What's next

Please see [[Configuration|Configuration]] to setup your keyboard.