There are two main package managers for Mac command line programs - ports, and homebrew. Depending on what you have done you may already have one installed and can simply follow that section. If you have neither then I advise you use macports as it has more packages.

### General Requirements

Install git - http://git-scm.com/downloads

Install python 3 (NOT 2) - https://www.python.org/downloads/

Install Xcode - https://itunes.apple.com/us/app/xcode/id497799835

Install the Xcode command line tools - https://developer.apple.com/downloads/index.action

Accept the Xcode license by opening it, or running `xcodebuild -license`

Open a terminal for the following steps. Choose either the macports or homebrew section below - not both.

### Macports

Install macports - https://guide.macports.org/#installing.xcode

Run `sudo port selfupdate` to update the list of port packages

In general, install the following packages

    sudo port install libusb

If you want to build for Teensy 1, Teensy 2, or other AVR based chip, install the following

    sudo port install avr-binutils avr-gcc avr-libc

If you want to build for Teensy 3, the Infinity Keyboard, or another ARM based chip, install the following

    sudo port install arm-none-eabi-binutils arm-none-eabi-gcc dfu-util

If you want to build the bootloader, install the following

    #need to install ruby?    
    sudo gem install serialport

If you want to debug,

    sudo port install screen
    cp 98-kiibohd.rules /etc/udev/rules.d
    udevadm control --reload-rules

If you don't know what to install, then install everything above. It won't hurt! :D

**NOTE:** The dfu Bootloader will not build correctly with the old version of
arm-none-eabi-gcc that Macports currently has (4.7.3). This is due to a bug
with lto (link time optimizations) which makes the resulting binary too big to
fit on the chip (must be less than 4096 Bytes).

### Homebrew

Install homebrew - http://brew.sh/

In general, install the following packages

    brew install libusb

If you want to build for Teensy 1, Teensy 2, or other AVR based chip, install the following

    brew tap larsimmisch/homebrew-avr
    brew install avr-binutils avr-gcc avr-libc

If you want to build for Teensy 3, the Infinity Keyboard, or another ARM based chip, install the following

    brew tap paxswill/homebrew-paxswill
    brew install arm-none-eabi-binutils arm-none-eabi-gcc dfu-util

If you want to debug,

    brew install screen
    cp 98-kiibohd.rules /etc/udev/rules.d
    udevadm control --reload-rules

### What's next

Please see [[Configuration|Configuration]] to setup your keyboard.