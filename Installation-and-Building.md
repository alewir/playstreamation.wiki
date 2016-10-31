## Installation instructions

   1. Prepare RaspbianOS according to [instructions here](https://github.com/alewir/playstreamation/wiki/OS-preparation)
   1. Go into home dir of *haso* user from pt.1 and execute all instructions from: [install.sh](https://github.com/alewir/playstreamation/blob/master/root/home/haso/install.sh). 

### Information about dependencies

Following dependencies should be installed automatically by `install.sh` script mentioned above:
   * _SVN client_ - required by installation script to get system files from GitHub
   * _daemontools_ - required to run system as a service
   * _TkImage_ - library for images handling in TkInter from Python 2.7
   * [Django](https://www.djangoproject.com/) - framework for creating configuration tool as a web application
   * [Fysom](https://github.com/oxplot/fysom) - framework used to incorporate FSM pattern into system logic
   * [pyping](https://github.com/certator/pyping) - library for periodically checking IP cameras connectivity
   * [pyzmq](https://github.com/zeromq/pyzmq) - ZeroMQ binding for Python

Other used dependencies:
   * [TkInter](https://docs.python.org/2/library/tkinter.html) library for GUI - system information panel (should be present in Python 2.7)

*NOTE:* When creating more installations on many Raspberry Pi instances, probably the easiest way to go is to use system image cloning tools. In such case one should skip step `Expand Filesystem` from *OS preparation* section and do it on all copies as the last step.

   * application for cloning OS to SD card: [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/).

## Operation & maintenance

### Default IP address of the RPi

It should be displayed on startup (on system information screen)

   * address: `192.168.1.188 (ip_address_of_system)`
   * netmask: `255.255.255.0`

### Changing IP address of monitor and cameras

   * URL: `ip_address_of_system:8080/config/`

### Setting/changing serial number

   * URL: `ip_address_of_system:8080/config/service`
   * admin pass: `secret`

### Remote access (for maintenance) through SSH

   * host: `192.168.100.199` (or `ip_address_of_system` - displayed on the system information screen at startup)
   * user: `haso` (if default used)
   * pass: `secret`

## Project setup for further development

Install GIT or SVN, e.g.:

    sudo apt-get install subversion

Create directory for the project, go into it and invoke command command:

    svn co https://github.com/alewir/playstreamation.git/trunk/ .

Most of the system logics is realized as (`*.py`) and Bash (`*.sh`) scripts.

Easy modification of both files types is possible with [JetBrains PyCharm IDE](https://www.jetbrains.com/pycharm/).

No special setup is necessary. Just open directory containing checked out project files with IDE mentioned above.

No building is necessary.

*NOTE:* For full function this system requires tools that are native for linux environment (so it will only partially work on Windows):

   * `daemontools` - for system services management (https://cr.yp.to/daemontools.html)
   * `omxplayer` - for capturing and playback of RTSP streams (http://omxplayer.sconde.net) 

