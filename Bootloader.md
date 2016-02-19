Some devices like the Teensy already come with their own bootloader. However, if you buy an individual chip for a pcb, then it most likely does not come with a bootloader, and must be flashed on by hand.

**TODO:** Is it possible to add steps for windows?

Building Bootloader
-------------------

> NOTE: Does not apply to Teensy based builds.

From this directory.

```bash
$ cd Bootloader
$ mkdir build
$ cd build
$ cmake ..
$ make
```

**Note:** If you are using windows, please use "wincmake" instead of "cmake"

Example output:

```bash
$ cmake ..
-- Compiler Family:
arm
-- Chip Selected:
mk20dx128vlf5
-- Chip Family:
mk20dx
-- CPU Selected:
cortex-m4
-- Compiler Source Files:
Lib/mk20dx.c;Lib/delay.c
-- Bootloader Type:
dfu
-- Bootloader Source Files:
main.c;dfu.c;dfu.desc.c;flash.c;kinetis.c;usb.c
-- Found Git: /usr/bin/git (found version "2.2.1")
-- Found Ctags: /usr/bin/ctags (found version "5.8")
-- Configuring done
-- Generating done
-- Build files have been written to: /home/hyatt/Source/controller/Bootloader/build
[master]: make                                 [~/Source/controller/Bootloader/build](hyatt@x230mas:pts/6)
Scanning dependencies of target kiibohd_bootloader.elf
[ 11%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/main.c.o
[ 22%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/dfu.c.o
[ 33%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/dfu.desc.c.o
[ 44%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/flash.c.o
[ 55%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/kinetis.c.o
[ 66%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/usb.c.o
[ 77%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/home/hyatt/Source/controller/Lib/mk20dx.c.o
[ 88%] Building C object CMakeFiles/kiibohd_bootloader.elf.dir/home/hyatt/Source/controller/Lib/delay.c.o
Linking C executable kiibohd_bootloader.elf
[ 88%] Built target kiibohd_bootloader.elf
Scanning dependencies of target SizeAfter
[100%] Chip usage for mk20dx128vlf5
     SRAM:  19%     3176/16384      bytes
    Flash:  2%      3736/126976     bytes
[100%] Built target SizeAfter
```


Loading Bootloader
------------------

> NOTE: Does not apply to Teensy based builds.

It's recommended to use an SWD-type flasher like a Bus Pirate.  There is a
convenience script for loading the firmware once the system is setup.

```bash
$ cd Bootloader/Scripts
$ ./swdLoad.bash
```

The above script requires Ruby, Ruby serial port module, git, and a
`/dev/buspirate` udev rule. If you need the serial port module then run

   gem install serialport libusb

Additional Notes:

* https://github.com/mchck/mchck/wiki/Getting-Started (See Bus-Pirate section)
* https://wiki.archlinux.org/index.php/Bus_pirate

### Cygwin - Bus Pirate

As usual, Cygwin requires quite a bit more setup than Linux (or Mac).
First, install the following Cygwin packages.

* gcc-core
* gcc-c++
* ruby
* rubygems
* gmp
* gmp-devel
* make
* autotools

Next, install the Ruby gems.

   gem install serialport libusb

Now, plug in the Bus Pirate.
Go to your device manager and locate the COMx port for the Bus Pirate and set the following.

```
Bits per second:   115200
Data bits:         8
Parity:            None
Stop bits:         1
Flow control:      None
```

Not the COMx number. For example, COM6 correlates to /dev/ttyS5 in Cygwin.

Clone the programmer [git repository](https://github.com/mchck/programmer)

Finally, ready to flash. Make sure to replace ttyS5 with your serial port.

```bash
programmer/flash.rb name=buspirate:dev=<serial port> <bootloader binary> <address>
programmer/flash.rb name=buspirate:dev=/dev/ttyS5 kiibohd_bootloader.bin 0
```