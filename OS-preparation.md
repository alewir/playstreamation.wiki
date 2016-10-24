## Operating System installation

Using Raspberry Pi default distribution Raspbian OS.
In this case JESSIE - https://www.raspberrypi.org/downloads/raspbian/

## Initial OS setup after installation

Log in with default user credentials:

    User: pi
    Pass: raspberry

Execute setup tool:

    sudo raspi-config

   * Select option I18n - and update _keyboard_ settings:
      - generic 105
      - english / english
      - ctrl+alt+backspace enabled
      - hostname = _playstreamation_

_VI-Modified_ installation

    sudo apt-get install vim

Remove everything from _motd_ file

    sudo vim /etc/motd

Press `d` so many times as necessary until file is empty, then press `escape` and type `:wq` and confirm it with `enter`.

### Create new user - *haso*

Execute following commands:

    sudo su -
    adduser haso
    exit

Default account data is:

    User: haso
    Pass: secret

*NOTE:* Installation scripts and the system itself depends on this username.

### Make *haso* user a _sudoer_

Add *haso* to *sudo* group:

    sudo adduser haso sudo

or 

    sudo usermod -a -G sudo haso

### Allow *haso* user executing _sudo_ without _root password_

*Allow file modification*

    chmod 640 /etc/sudoers

*Add the line at the end of above file*

    haso ALL=(ALL) NOPASSWD: ALL

*Revert to original file permissions*

    chmod 440 /etc/sudoers

### Remove default Raspbian user
    sudo su -
    deluser pi
    rm -rvf /home/pi
    exit

### Update permissions for omxplayer process executed by _haso_ user

*NOTE:* Without this one can get `/dev/vchiq` access related error.

    su -
    echo 'SUBSYSTEM=="vchiq",GROUP="video",MODE="0660"' > /etc/udev/rules.d/10-vchiq-permissions.rules
    usermod -aG video haso
    reboot

### Dependencies installation

_SVN client_ - required by installation script to get system files from GitHub

    sudo apt-get install subversion

_daemontools_ - required to run system as a service

    sudo apt-get install daemontools daemontools-run

_ZeroMQ_ inter-process communication queue (requires `libsodium` library) for buttons event orchestration - [detailed installation instruction](https://github.com/alewir/playstreamation/wiki/ZeroMQ)

_TkImage_ library for Python 2.7

    sudo apt-get install python-imaging-tk

*NOTE:* Following additional dependencies will be installed automatically by `install.sh` script:
   * [Django](https://www.djangoproject.com/) framework for configuration tool (web application)
   * [Fysom](https://github.com/oxplot/fysom) framework used to incorporate FSM pattern in system logic
   * [pyping](https://github.com/certator/pyping) library for periodically checking IP cameras connectivity
Other dependencies:
   * [TkInter](https://docs.python.org/2/library/tkinter.html) library for GUI - system information panel (should be present in Python 2.7)

## Disk - using full space on SD card

Invoke _Expand Filesystem_ through `raspi-config`.

## Screen & Video

### Basic video configuration 

*IMPORTANT:* This is dependent on the screen you use. This example assumes using *10" HDMI IPS screen 1024x600* (e.g. https://botland.com.pl/wyswietlacze-ips/4218-ekran-ips-10-1024x600-z-zasilaczem-dla-raspberry-pi.html). 

Edit `/boot/config.txt` and set following parameters (change existing or add as new if were not present):

    disable_overscan=1
    framebuffer_width=1024
    framebuffer_height=600
    hdmi_group=2
    hdmi_mode=87
    hdmi_cvt=1024 600 60 3 0 0 1
    hdmi_drive=2

### Disabling screen saver

Edit file `/etc/kbd/config` and set values:

    BLANK_TIME=0
    BLANK_DPMS=off
    POWERDOWN_TIME=0

In file `/etc/rc.local` before add following line before `exit 0`:

    /usr/bin/setterm -blank 0 -powersave off -powerdown 0

or this, alternative version (quiet=better):

    sh -c '/usr/bin/setterm -blank 0 -powersave off -powerdown 0 < /dev/console > /dev/console 2>&1'

### Loading screen with branding logo

#### Hide Raspberry Logo at boot

Edit `/boot/cmdline.txt` and add `logo.nologo` parameter like this:

    logo.nologo dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait

#### Hide Raspberry log output information at boot

Edit `/boot/cmdline.txt` - add `quiet`, and update `loglevel=3` & `console=tty3` parameters like this:

    logo.nologo dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty3 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait loglevel=3 quiet

#### Install *fbi* application

This program displays images using the Linux framebuffer device. Supported formats: PhotoCD, jpeg, ppm, gif, tiff, xwd, bmp, png. It tries to use ImageMagick's convert for unknown file formats.

    apt-get install fbi

Copy your custom splash image to `/etc/` and name it `splash.jpg` (we're actually using symbolic link here).

Next, create an init.d script called `asplashscreen` in `/etc/init.d/`.

*NOTE:* I chose `asplashscreen` with an `a` at the beginning to be sure it starts first.

    #! /bin/sh
    ### BEGIN INIT INFO
    # Provides:          asplashscreen
    # Required-Start:
    # Required-Stop:
    # Should-Start:      
    # Default-Start:     S
    # Default-Stop:
    # Short-Description: Show custom splashscreen
    # Description:       Show custom splashscreen
    ### END INIT INFO

    do_start () {
      /usr/bin/fbi -T 1 -noverbose -a /etc/splash.jpg
      exit 0
    }

    case "$1" in
      start|"")
        do_start
        ;;
      restart|reload|force-reload)
        echo "Error: argument '$1' not supported" >&2
        exit 3
        ;;
      stop)
        # No-op
        ;;
      status)
        exit 0
        ;;
      *)
        echo "Usage: asplashscreen [start|stop]" >&2
        exit 3
        ;;
    esac

Then make that script executable and install it for init mode rc-s:

    sudo chmod a+x /etc/init.d/asplashscreen
    sudo insserv /etc/init.d/asplashscreen

## External Watchdog - connected to Raspberry Pi `reset pin` (OPTIONAL)

"Why do you need a external Hardware WatchDog on an Arduino or Raspberry Pi? The reason is the internal watchdog is disabled in the boot loader for the Arduino and the Raspberry Pi watchdog is unreliable and difficult to use." (source: http://www.switchdoc.com/dual-watchdog-timer).

Check also internal Watchdog description [in here](https://github.com/alewir/playstreamation/wiki/Useful-information).