# Tiny Tapeout IR PMOD

![Tiny Tapeout IR PMOD](https://github.com/flummer/tt-ir-pmod/raw/main/RENDER/tt-ir-pmod-front-large.png "Tiny Tapeout IR PMOD")

This is a simple IR blaster PMOD, that is designed to work with the [TV-B-GONE](https://tinytapeout.com/chips/ttsky25a/tt_um_tv_b_gone) project on [Tiny Tapeout SKY 25a](https://tinytapeout.com/chips/ttsky25a/)

It is essentially 3 high powered 940nm IR LEDs driven with a few transistors and some capacitors to help keep the power rail somewhat stable. In addition, there are two signal LEDs hooked up in an active low configuration.

From rev. 1.2 there are also current limiting resistors on the 3 IR LEDs. Use 15 ohm on each for a max of 100mA on each LED, 47 or 56 ohm instead to keep the overall current at a max of about 100mA (the PMOD standard doesn't like more than 100mA draw on a single PMOD, but the Tiny Tapeout demoboard can handle a little more in peaks)

In rev. 1.3, the control input is AC coupled and only a pulsed signal will result in the IR LEDs being driven. Chosing 0 (zero) ohm series resistors for the IR LEDs is an option for best blast performance, but the power usage might peak a little over what some dev board might like, though the Tiny Tapeout ETR demo board that comes with the TT SKY 25a chip seems to be OK with that and handles it OK.

In rev 1.4, the main bulk capacitor has been increased to 680uF to help with peak current draws and a series 15 ohm resistor is added on the input to limit the inrush current for charging the cap. With 15 ohm resistors on each of the LEDs, the peak current draw from the demo board seems to stay below 80 mA and IR blast seems to still work at several meters, even through a glass window.

There is a jumper to select between ```OUT``` (pin 0) and ```OUT_N``` (pin 1). For normal operation use the ```OUT_N``` as the transistor combination assumes an activ low signal. From rev. 1.3 you don't need to disconnect, but this can be used to keep the IR LEDs off or by using the ```OUT``` option, inverted. In rev 1.4 the jumper is not needed anymore, as it has been hardwired to the ```OUT_N``` configuration (that is what should be used with the [TV-B-GONE](https://tinytapeout.com/chips/ttsky25a/tt_um_tv_b_gone) project on [Tiny Tapeout SKY 25a](https://tinytapeout.com/chips/ttsky25a/)), but the trace can be cut (between the pads) and a pin header mounted if you need to use the PMOD for other configurations.


## Useful links

The [schematic as a PDF](https://github.com/flummer/tt-ir-pmod/raw/main/schematics.pdf) is included for reference.

You can also have a look at the design using [KiCanvas](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2Fflummer%2Ftt-ir-pmod) or view the [Interactive HTML BOM](https://htmlpreview.github.io/?https://github.com/flummer/tt-ir-pmod/blob/main/bom/ibom.html) if you need to assemble one yourself.


## Designed in KiCad v10

To open the project, you will need to install a recent release version or one of the nightly builds, KiCad v9 or earlier won't open this design directly.


## License

The hardware design of the `main` branch of this repository is released under the following license:

* the "Creative Commons Attribution-ShareAlike 4.0 International License"
  (CC BY-SA 4.0) full text of this license is included in the LICENSE file
  and a copy can also be found at
  [http://creativecommons.org/licenses/by-sa/4.0/](http://creativecommons.org/licenses/by-sa/4.0/)