# Remote Control from Ubuntu Linux

## References
* https://www.basecamelectronics.com/serialapi/
## CAME-TV-Single Manual
* "FULL" Reset IMU Angle
  * Get rid of Micro USB Cable from Gimbal
  * Turn off and on CAME-TV-Single (Reset IMU as 0 degree for current state.)
* Connect Micro USB(It's UART, Not USB).

* Check out https://github.com/wom-ai/sbgc-api-examples/blob/master/LinuxSerialControl/
* Compile using Cmake
```
$ mkdir build
$ cd build 
$ cmake .. // configuration on parent directory
$ make     // actual compilation
```
* Run ```./LinuxSerialControl```
```
$ make && ./LinuxSerialControl 
trying to open /dev/ttyUSB0...
open /dev/ttyUSB0 by FD(3)
LinuxComObj's fd is set as FD(3)
LED_ON
version info:
writeByte(62) on FD(3)
writeByte(86) on FD(3)
writeByte(0) on FD(3)
writeByte(86) on FD(3)
writeByte(0) on FD(3)
[header]---------------------
0x3e	(62)
0x56	(86)
0x12	(18)
0x68	(104)
[body]---------------------
board_ver: 31(0x1f)
firmware_ver: 2569(0xa09)
0x51	(81)
angle info:
writeByte(62) on FD(3)
writeByte(73) on FD(3)
writeByte(0) on FD(3)
writeByte(73) on FD(3)
writeByte(0) on FD(3)
[header]---------------------
0x3e	(62)
0x49	(73)
0x12	(18)
0x5b	(91)
[body]---------------------
[000] imu_angle:       0.000	(0x0)
[000] rc_target_angle: 0.000	(0x0)
[000] rc_speed:        0	(0x0)
[001] imu_angle:       0.000	(0x0)
[001] rc_target_angle: 0.000	(0x0)
[001] rc_speed:        0	(0x0)
[002] imu_angle:       3.801	(0xad)
[002] rc_target_angle: 3.801	(0xad)
[002] rc_speed:        0	(0x0)
0x5a	(90)
moving...
Set RPY=(0, 0, 0)...
writeByte(62) on FD(3)
writeByte(67) on FD(3)
...
```
## Hardware Abstraction Layer
* Message Construction Module: https://github.com/wom-ai/sbgc-api-examples/tree/master/libraries
  * There is original one for Arduino.
  * @streoboy wrote another one for Linux
    * https://github.com/wom-ai/sbgc-api-examples/blob/master/libraries/SBGC_Linux/SBGC_Linux.cpp

## SimpleBGC GUI for Calibration and Debuging
* Download SimpleBGC_GUI_2_56b7.zip Only for CAME-TV-Single (https://www.basecamelectronics.com/downloads/32bit/)
* **Install Oracle JAVA, Not OpenJDK** 
  * Reference: https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04
```
$ java -version
java version "1.8.0_291"
Java(TM) SE Runtime Environment (build 1.8.0_291-b10)
Java HotSpot(TM) 64-Bit Server VM (build 25.291-b10, mixed mode)
```
* Modify `run.sh`
```
javaw -> java
```
* Run SimpleBGC
```
$ sh ./run.sh
```

## HOWTO CAME-TV Gimbal
* https://cametvblog.com/now-that-you-own-a-came-tv-gimbal-the-basics/
* https://cametvblog.com/how-do-i-download-install-and-launch-simplebgc-software-on-mac-osx/
* https://cametvblog.com/came-tv-authorized-versions-of-the-simplebgc-software/
* https://cametvblog.com/how-do-i-know-what-version-software-to-use-with-my-gimbal/
* https://cametvblog.com/how-to-properly-replace-your-came-single-battery/

### How to restore CAME-TV-Single Gimbal
* https://cametvblog.com/how-to-restore-came-tv-came-single-gimbal-stabilizer-to-default-profile/