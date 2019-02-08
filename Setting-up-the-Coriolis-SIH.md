Romain Chiappinelli - Coriolis g Corporation - January 2019

Required Hardware:
- a desktop computer
- a [PX4 compatible hardware autopilot](https://docs.px4.io/en/flight_controller/), with its USB cable
- a USB to UART converter (necessary for the vehicle display in FlightGear). Additional information and wiring are described on this [page](https://github.com/romain-chiap/PX4_SIH_QuadX/wiki/Wiring-the-serial-port).
- a [PX4 compatible RC transmitter](https://docs.px4.io/en/getting_started/rc_transmitter_receiver.html). Alternatively, a user willing to use the sih without a transmitter can use a [joytick](https://docs.qgroundcontrol.com/en/SetupView/Joystick.html) for instance.

Required software:
- it is assumed that the user is able to compile the [PX4 Firmware](https://github.com/PX4/Firmware) (tested on version 1.8.2)
- it is also assumed that the user knows the basis of [QGroundControl](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html).
- [Java Runtime Environment (JRE)](https://www.oracle.com/technetwork/java/javase/downloads/index.html) (necessary for the vehicle display in FlightGear).
- [FlightGear](http://home.flightgear.org/) (necessary for the vehicle display)

# Compiling and running the Coriolis SIH
  1. Clone or download the [PX4_SIH_QuadX](https://github.com/romain-chiap/PX4_SIH_QuadX) repository
  2. Copy the **PX4_SIH_QuadX/PX4/modules/sih/** folder and its content and paste it into the [PX4 Firmware](https://github.com/PX4/Firmware) *Firmware/src/modules*
  3. Add the sih into the makefile in *Firmware/boards/..*, for instance open *Firmware/boards/auav/x21/default.cmake*, and under MODULES add the line `sih`.
  4. Copy the file **sih.msg** and paste it in *Firmware/msg*. Then in *Firmware/msg/CMakeLists.txt*, add in the following line `sih.msg`.
  5. In the Terminal, run a `make clean`. Then compile and upload the firmware to the board, for instance `make auav_x21 upload`
  6. In QGC, select the airframe _HIL Quadcopter X_ and let the autopilot reboot. Then go to the NSH console and start the sih by typing `sih start`, the states of the sih can be checked by typing `listener sih`. The memory and CPU requirement of the sih can be checked with the `top` command.

At this point the sih is running, using the RC transmitter, the user could arm the system and simulate a flight. In the map in QGroundControl, the vehicle should be moving and its attitude changing. Mission, modes and failsafe can be simulated as well. The logs can be extracted as after a normal flight.

**Note**, a user willing the sih module to start automatically might refer to [this page](https://dev.px4.io/en/concept/system_startup.html#customizing-the-system-startup)


# Adding a vehicle and launching FlightGear
1. Copy the **PX4_SIH_QuadX/FlightGear/Aircraft/quad/** folder and its content and paste it in the **Aircraft** folder of FlightGear. Ususally something like _C:\Program Files\FlightGear 3.4.0\data\Aircraft_ in Windows or _/usr/share/games/flightgear/Aircraft_ in Ubuntu.
2. Launch FlightGear from the terminal 

- in Windows (needs to be modified according the FlightGear version)
```
C:
cd C:\Program Files\FlightGear 3.4.0

SET FG_ROOT=C:\Program Files\FlightGear 3.4.0\data
.\\bin\fgfs --aircraft=quad --fdm=null --native-fdm=socket,in,30,localhost,5502,udp --enable-rembrandt --enable-clock-freeze --disable-clouds --start-date-lat=2004:06:01:11:00:00 --in-air --enable-freeze --airport=CYUL --runway=10 --altitude=500 --heading=113 --offset-distance=1 --offset-azimuth=0
```
   - in Linux 
```
fgfs --aircraft=quad --fdm=null --native-fdm=socket,in,30,localhost,5502,udp --fog-fastest --disable-clouds --start-date-lat=2004:06:01:09:00:00 --disable-sound --in-air --enable-freeze --airport=CYUL --runway=10 --altitude=500 --heading=113 --offset-distance=1 --offset-azimuth=0 --enable-terrasync --prop:/sim/rendering/shaders/quality-level=0 &
```

FlightGear should be open with a view on the quad. 
- The view can be modified by pressing `v`
- It is possible to zoom in with `x` and zoom out with `Shift+x`
- Some views allow for a rotation of the viewpoint by right clicking in the background and dragging the mouse.

# Displaying the SIH in FlightGear
Once the sih and FlightGear are running, the sih can be redirected to FlighGear to display the vehicle trajectory.
1. Connect the USB to UART on the Debug port (on the auav-x21 this is the Serial 5 on UART7). If the Debug port is not Serial5, `"/dev/ttyS5/"` needs to be modified to the correct serial number in _sih.hpp_ (and the Firmware needs to be recompiled).
2. The serial to UDP bridge can be configured by editing [SerialToUDP.config](https://github.com/romain-chiap/PX4_SIH_QuadX/blob/master/Serial_to_UDP_Java/SerialToUDP.config). The serial port name should be configured to match the serial port of the USB to UART converter.
3. Opening a terminal pointing to the Serial_to_UDP_Java folder, the Serial to UDP bridge can be launched by typing `java -jar SerialToUDP.jar -v`. The `-v` starts the verbose mode. **Note** if SerialToUDP.jar fails to open the serial port, but the serial port is correct, the user should attempt to close QGroundControl and try again.

If FlightGear is running correctly, the quad should be displayed on the ground. 

When arming the system and throttling up, the quad should respond to the user inputs.

![](https://github.com/romain-chiap/PX4_SIH_QuadX/blob/master/Documentation/img/FG_screenshot.png)
