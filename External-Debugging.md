If there are more serious issues with the firmware, or you're trying to debug USB related issues (which prevents you from looking at the USB Virtual Serial Port). Otherwise, just use the [Virtual Serial Port](https://github.com/kiibohd/controller/wiki/Debugging).

However, to use the external debugging you need some additional tools. And perhaps some minor soldering.

# Tools

Here's a list of tools needed, with a list of possible options.

* Second computer (might be optional)
* USB to UART adapter
  * https://www.sparkfun.com/products/12942
  * http://www.amazon.com/Plugable-Adapter-Prolific-PL2303HX-Chipset/dp/B00425S1H8/ + http://www.amazon.com/Ultra-Compact-RS232-Converter-Female/dp/B00OPTOKI0/
  * http://www.amazon.com/Blue3D-Ft232rl-Serial-Adapter-Arduino/dp/B012YUANZK/
* Breakout Cable
  * https://www.sparkfun.com/products/9556

# Hardware Setup

You'll need to connect the USB to UART adapter. This will require locating 4 pins on the PCB.

* +5V
* Vss (otherwise known as GND)
* Tx (last Tx, i.e. Tx2, keyboard dependent)
* Rx (last Rx, i.e. Rx2, keyboard dependent)

Next you'll need to connect everything together.

1. Attach breakout cable to USB to UART adapter
2. Find the equivalent pins on the UART adapter
  * +5V is often called Vcc (make sure it's 5V)
  * Vss is often called Gnd
  * Tx and Rx need to be swapped. This is because it's from the perspective of that device. Don't worry if you mix this up, you can just swap later.
3. Either solder header pins or wires to the keyboard pcb for the required pins

TODO

# Firmware Setup

TODO

# CLI Setup

TODO