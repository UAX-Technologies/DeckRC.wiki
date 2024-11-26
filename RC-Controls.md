# Overview
The simplest way to use the controls of the Steam Deck with an existing drone, robot, or sub is to use QGroundControl (QGC) to send mavlink-based controls to the vehicle.

# Controller Drivers
Two options for controller driver are supported.

## Steam
The pre-installed Steam program is capable of fully managing the controls of the Steam Deck. This will be familiar to most users of the Steam Deck. An overlay button allows access to the menu to change the controls. Alternatively the Steam program settings can be used.

The easiest way to change your controls for use with QGC is to alter the "Desktop Profile". This is the profile used when a game or other Steam managed program is not launched.

## SC-Controller
A program called [SC-Controller](https://github.com/kozec/sc-controller) (Based on [Standalone Steam Controller Driver](https://github.com/ynsta/steamcontroller)) can be used as a user-mode driver. This program can be automatically installed by the setup script for DeckRC.


# Steam Deck Controller Explanation
The Steam Deck has a built in controller that is connected over an internal USB hub. The controller has a lineage that starts with the original Steam Controller from Valve. This means it has a similar behavior with respect to drivers. Without any software loaded, the controller is in "lizard mode". In this mode it will emulate a simple mouse, scroll wheel, and a few buttons like esc, enter, and space. This is a fixed mapping that is designed for use before drivers load or in the event of a crash.

The drivers for the controller are largely based in user space. A program running on the Steam Deck (typically Steam or SC-Controller) will send a command to the controller to disable the lizard mode. In normal mode the controller inputs are available to be read by a program which then interprets them according to a mapping.

The mapping program will take buttons, axes, and track pad inputs from the controls and convert them to joystick buttons, mouse clicks, etc.