# JMK 3x3 Numpad

A custom 3x3 macropad based on the ATmega32U4 Pro Micro.

* Keyboard Maintainer: [Jamaki5](https://github.com/Jamaki5)
* Hardware Supported: ATmega32U4 Pro Micro
* Hardware Availability: Handwired

Make example for this keyboard (after setting up your build environment):

    make handwired/jmk/numpad_3x3:default

Flashing example for this keyboard:

    make handwired/jmk/numpad_3x3:default:flash

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

The keyboard uses the Caterina bootloader.

To enter bootloader mode, quickly reset the Pro Micro twice by connecting RST to GND twice.
