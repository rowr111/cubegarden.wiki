So you want to use a badge to do cubegarden development?  
You must wire it up to a raspberry pi, you cannot plug the raspberry pi directly in.  Here's how:

We'll use the [GPIO](https://www.w3schools.com/nodejs/nodejs_raspberrypi_gpio_intro.asp)s on the Raspberry PI to communicate with badge over
the [SWD](https://en.wikipedia.org/wiki/JTAG#Serial_Wire_Debug) [bus](https://en.wikipedia.org/wiki/Bus_(computing)) to load the firmware.

```
   40-pin header on the Raspberry Pi (pin 1 is the corner closest to the metal shield with the debossed raspberry pi logo)

           +3V3 1  2   +5V
   GPIO2   TDO  3  4   +5V
   GPIO3        5  6   GND
   GPIO4   TDI  7  8   TXD0    RX
           GND  9  10  RXD0    TX
   GPIO17 SRES  11 12  GPIO18  NMI
   GPIO27  SWD  13 14  GND
   GPIO22  SCK  15 16  GPIO23  TRST
```

* Connect SWD to pin 13
* Connect SWC to pin 15
* Connect SRES to pin 11
* Connect RX to pin 8
* Connect TX to pin 10
* Connect a GND (say, pin 9)

The pin numbers are labelled on the headers on the component side of the board (non-OLED side).

Did your wires fall out? see these photos to help remind you how to wire them up:

![](https://github.com/rowr111/cubegarden/blob/master/hardware/bm-badge-side.jpg)
![](https://github.com/rowr111/cubegarden/blob/master/hardware/bm-rpi-side.jpg)
