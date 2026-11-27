# Pico2Maple Changelog

## 2026-11-26

* Add support for BitLinkDC in BLE mode

## 2026-11-15

* Added a VMU Menu (OLED required). Switch to any existing VMU on the device or create new VMUs for existing GameIDs.
  * Accessible using **Select + LB + RB**
* Add support for BT mice.
* Improved BT reconnection behaviour for non-gamepad device.
* Added VMU screen mirroring for Dreamwave controller.
* Update pico-sdk and btstack

## 2026-06-14

* Added an 'unknown USB controller' path for USB devices with unknown vid/pid but report themselves as a gamepad in their HID report descriptor. This uses a predefined layout for buttons and axes.
  * Buttons (starting at b0): X, A, B, Y, LB, RB, LT, RT, SELECT, START, L3, R3
  * Axes (in order of reporting): X, Y, Right-X, Right-Y, Left Trigger, Right Trigger
* Added basic rumble support for the New Steam Controller over USB/BT.
* Tested and confirmed [Pulsar Dreamcast BLE](https://github.com/alwaysEpic/pulsar-dreamcast-ble) support (0.2.8 tested)

## 2026-05-24

* Fixed regression in the way Maple rumble commands are handled
* Improved Steam Controller 2026 support for USB, experimental rumble added

## 2026-05-16

* Basic support for Steam Controller 2026 via direct USB, the 'puck', and Bluetooth

## 2026-04-05

* Update TinyUSB library to 0.20.0. Improves USB stability for hotswapping and supports more devices.
* Added support for RP2040 chips. UF2 firmwares are universal for RP2040 and RP2350.

## 2026-03-06

* Added/confirmed support for a huge number of new devices. A big thank you to KetsubanSolo and tango_durango for their help testing so many new devices. 
* Improved BT reconnection behavior by properly storing BT keys. Reconnecting devices should be faster, and some devices that always had to be re-paired should now reconnect as expected.
* Logitech Lightspeed USB dongles for g305 and g502 mice should now be detected properly
* Fix a bug in rumble for PS4/5 controllers connected via USB causing dropped rumble events
* Notification system: launching games while GameID is active will show the title of the game across the top of the oled for a period.
  * This is an experimental feature with other possible uses. Feedback is appreciated.

## 2026-02-05

* GameID is now a supported feature. Many thanks to Derek (aka ateam) for including Pico2Maple as a supported GameID device in OpenMenu
  * GameID requires a GDEMU, an SD card, and at least [version 1.2 of OpenMenu](https://github.com/DerekPascarella/openMenu-Virtual-Folder-Bundle/releases)
  * GameID can be enabled by incrementing the VMU to slot 11. `GID` will be shown on the OLED to indicate that it is active
  * When starting a game through OpenMenu, a VMU specific to that title will be loaded and used
* VMU buzzer PWM signals are now available on GPIO3. The PWM signal is 1-to-1 with what a real VMU emits and can be used to drive an external buzzer circuit
* An alternate pin layout is available by grounding GPIO15. The alternate layout should better accommodate third-party RP2350 boards such as the RP2350-Zero

## 2025-12-29

* Support pairing and use of some BT keyboards (only one has been tested)
* Add support for SJ@JX arcade stick USB board
* Improve maple timings

## 2025-11-15

* Improved Switch Pro controller support on USB and BT

## 2025-10-24

* Added rumble support for PS4, PS5, and Xbox controllers on USB and BT. Select + Dpad Down to enable/disable.

## 2025-10-04

* Improved deadzone handling of analog sticks for all XInput devices using USB

## 2025-09-25

* Fixed bug in custom mappings where left and right bumpers were ignored
* Added text mapping download to [Pico2Maple Mapper tool](https://cluoma.github.io/Pico2Maple-config/) for easy SD card loading

## 2025-09-07

* Added a new layout which will appear as an official Dreamcast Racing Wheel to games that support it. Press Select + Dpad Left to enable.
* Added support for Logitech G29 Racing Wheel via USB with PS4 mode. Have a racing wheel you want supported? Make a GitHub issue or join the Discord server to discuss!

## 2025-08-01

* Fully tested USB and BT support for PlayStation 4 controller. Many third-party PS4 compatible controllers will be detected but are untested.
* Move to pico-sdk 2.2.0

## 2025-07-17

* Fully tested USB support for PlayStation 3 controller. Many third-party PS3 compatible controllers will be detected but are untested. GP-2040CE now works with either PS3 or XInput modes.
* Improved Twin Stick controller mapping to accommodate Hori 360 Twin Sticks.
* BT support for Dreamwave controller.

## 2025-06-14

* Experimental support for custom controller layouts/remapping, an SD card is required to load the layout. More info at [CONTROLLER_LAYOUTS.md](CONTROLLER_LAYOUTS.md).

## 2025-05-18

* Added a Fight Stick layout to accommodate typical stick layouts where the fifth and sixth buttons are RB and RT. Press Select + Y to enable. This layout remaps RB and RT inputs to the Z and C buttons on the Dreamcast respectively.

## 2025-05-13

* Implemented HID report parsing for handling a wider range of USB devices. PS3/4 controllers *may* work, give it a try
* Much improved USB mouse compatibility with proper HID parsing
* Small improvements to controller input handling

## 2025-04-09

* Wireless support for Pico2 W boards. A USB device will be used if detected, otherwise will search for a bt device.
* Refactoring of USB code

## 2025-03-03

* Add support for Twin Stick layout, press Select+X to enable
* OLED improvements
* Change VMU data location on flash storage, backup your internal VMU data before updating
* Automatically backup internal VMU data to microSD card on boot
* Additional stability improvements in preparation for bluetooth support

## 2025-02-09

* Improved stability of the Maple bus
* Additional OLED display features showing what type of device is active (controller, keyboard, or mouse)

## 2024-12-15

* Initial release