Romain Chiappinelli - Coriolis g Corporation - January 2019

Required Hardware:
- a desktop computer
- a [PX4 compatible hardware autopilot](https://docs.px4.io/en/flight_controller/), with its USB cable
- a [USB to UART converter](https://www.robotshop.com/ca/en/usb-to-ttl-converter-bk004.html), with cables to be connected to the hardware autopilot (necessary for the vehicle display in Flightgear).
- a [PX4 compatible RC transmitter](https://docs.px4.io/en/getting_started/rc_transmitter_receiver.html). That can be a [PS3 or PS4 joytick](https://docs.qgroundcontrol.com/en/SetupView/Joystick.html) for instance.

Required software:
- it is assumed that the user is able to compile the [PX4 Firmware](https://github.com/PX4/Firmware) (tested on version 1.8.2)
- it is also assumed that the user knows the basis of [QGroundControl](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html).
- [Java Runtime Environment (JRE)](https://www.oracle.com/technetwork/java/javase/downloads/index.html) (necessary for the vehicle display in Flightgear).

# Compiling the Coriolis SIH
  1. Clone or download the [PX4_SIH_QuadX](https://github.com/romain-chiap/PX4_SIH_QuadX) repository
  2. Copy and past the **PX4_SIH_QuadX/PX4/modules/sih/** folder and its content into the [PX4 Firmware](https://github.com/PX4/Firmware) *Firmware/modules*
  3. Add `sih` into the makefile in *Firmware/boards/..*, for instance *Firmware/boards/auav/x21/default.cmake* under MODULES.
  4. Copy and past the file **sih.msg** in *Firmware/msg*. Then add `sih.msg` in *Firmware/msg/CMakeLists.txt*
  5. In the Terminal, run a `make clean`. Then compile and upload the firmware to the board, for instance `make auav_x21`
  6. In QGC, select the airframe _HIL Quadcopter X_ and let the autopilot reboot. Then go to the NSH console and start the sih by typing `sih start`, the states of the sih can be checked by typing `listener sih`. The memory and CPU requirement of the sih can be checked with the `top` command.

At this point the sih is running, using the RC transmitter, the user could arm the system and simulate a flight. In the map in QGroundControl, the vehicle should be moving and its attitude changing. Mission, modes and failsafe can be simulated as well. The logs can be extracted as after a normal flight.

**Note**, a user willing the sih module to start automatically might refer to [this page](https://dev.px4.io/en/concept/system_startup.html#customizing-the-system-startup)