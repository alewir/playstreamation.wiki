# Build requirements and main dependencies

   * Command line SVN client
   * Python 2.7 (v11+)
   * [Tkinter](https://docs.python.org/2/library/tkinter.html) library for GUI 
   * [Django](https://www.djangoproject.com/) framework for configuration web application 
   * [ZeroMQ](https://github.com/alewir/playstreamation/wiki/ZeroMQ) inter-process communication queue (requires `libsodium` library) for buttons event orchestration
   * [Fysom](https://github.com/oxplot/fysom) framework to incorporate FSM pattern in system logic  

# Code checkout

Use command:

    svn co https://github.com/alewir/playstreamation.git/trunk/ .

# Project setup

Most of the system logics is realized as (`*.py`) and Bash (`*.sh`) scripts.

Easy modification of both files types is possible with [JetBrains PyCharm IDE](https://www.jetbrains.com/pycharm/).

# Installation instruction

When creating more installations probably the easiest way to go is to use system image cloning tools.

   - application for cloning OS to SD card: [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/).

For full installation one needs to:
   1.  prepare RaspbianOS according to [instructions here](https://github.com/alewir/playstreamation/wiki/OS-preparation)
   1. in home dir of user prepared in previous instruction point, execute instructions from: [install.sh](https://github.com/alewir/playstreamation/blob/master/root/home/haso/install.sh). 

NOTE: For fully functioning system requires tools that are native for linux environment (so it will only partially work on Windows):

   * `daemontools` - for system services management (https://cr.yp.to/daemontools.html)
   * `omxplayer` - for capturing and playback of RTSP streams (http://omxplayer.sconde.net) 

# Operation & maintenance

## Setting correct system time (for logging purpose), e.g.:

`sudo date -s "Thu Sep  8 6:55:00 UTC 2016"`

## Default IP address of the RPi

It should be displayed on startup (on system information screen)

   * address: `192.168.1.188 (ip_address_of_system)`
   * netmask: `255.255.255.0`

## Changing IP address of monitor and cameras

   * URL: `ip_address_of_system:8080/config/`

## Setting/changing serial number

   * URL: `ip_address_of_system:8080/config/service`
   * admin pass: `secret`

## Remote access (for maintenance) through SSH

   * host: `192.168.100.199` (or `ip_address_of_system` - displayed on the system information screen at startup)
   * user: `haso` (if default used)
   * pass: `secret`
