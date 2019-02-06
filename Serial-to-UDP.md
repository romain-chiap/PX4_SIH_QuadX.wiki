The serial_to_UDP is a console application written in Java to redirect the position and attitude send from the autopilot towards FlightGear. [Java Runtime Environment (JRE)](https://www.oracle.com/technetwork/java/javase/downloads/index.html) is necessary.

The autopilot send the position and orientation of the vehicle from a serial connection to the desktop computer.
SerialToUDP reads these information and convert them to UDP format, to be sent to FlightGear

# How to use the serial to UDP application

The executable jar file (.jar) and its configuration file (.config) can be found in [Serial_to_UDP_Java](https://github.com/romain-chiap/PX4_SIH_QuadX/tree/master/Serial_to_UDP_Java)

The .config file can be open as a text file to edit the connection before calling the executable (i.e. serial port name, bauds rate, IP address and UDP port).

The executable can be called from a terminal pointing to its folder by typing `java -jar SerialToUDP.jar -v`, where `-v` enables the verbose mode.

# About the Serial message sent by the autopilot
The **sih** module send a serial message on the given serial port every 40ms. The serial port and Bauds rate can be configured in `Sih::run()` in the file [sih.cpp](https://github.com/romain-chiap/PX4_SIH_QuadX/blob/master/PX4/src/modules/sih/sih.cpp).

The message is an ASCII string containing 69 characters. A typical message will look like that:

`T0002975,P+454671160-737578370+0032340,A+0215+0054+1651,U+45+56+54+43`

where 
- `T` stands for simulation time [ms] (in this case T=2.975 s)
- `P` stands for gps Position in latitude [1e-7 deg], longitude [1e-7 deg] and altitude AMSL [mm] (in this case latitude=45.4671160 deg, longitude=-73.7578370 deg, altitude=32.34 m)
- `A` stands for attitude (i.e. orientation), the three following numbers are roll-pitch-yaw Euler angles [1e-1 deg] (in this case roll=21.5 deg, pitch=5.4 deg, yaw=165.1 deg)
- `U` are the motor signals in percent (actually ranging from 0 to 99). In this example U1=45%, U2=56%,U3=54%, and U4=43%

# About the UDP message sent to FlightGear
[FlightGear](http://home.flightgear.org/), an open source flight simulator is used to display the drone position and attitude. FlightGear can be used a display tool by [disabling its flight dynamic model (fdm)](http://wiki.flightgear.org/Property_Tree/Sockets#Using_Proprietary.2FExternal_FDMs).

The UDP message sent to FlightGear must be 408 binary bytes big endian format and should correspond to the structure described in [net_fdm.hxx](https://github.com/FlightGear/flightgear/blob/next/src/Network/net_fdm.hxx)

The UDP message will look something like that 
```
0x00,0x00,0x00,0x18,0x00,0x00,0x00,0x00,0xXX,0xXX,0xXX,0xXX,0xXX,0xXX,0xXX,0xXX,...
```
where the first four bytes corresponds to the version (i.e. 24=0x18), then four bytes of padding (i.e. 0), then eight bytes for the longitude in radians converted to Big-Endian binary format, and so on. `agl` the above ground level can be set to zero without any problem, only the 'altitude' matters. For a minimal visualization, 6 degrees of freedom are needed (all the other variables can be set to zero, but need to be sent):     
   - double longitude;		// geodetic (radians)
   - double latitude;		// geodetic (radians)
   - double altitude;		// above sea level (meters)
   - float agl=0;		// above ground level (meters), can be set to zero
   - float phi;			// roll (radians)
   - float theta;		// pitch (radians)
   - float psi;			// yaw or true heading (radians)