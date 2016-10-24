## Operating System installation

Using Raspberry Pi default distribution Raspbian OS.
In this case JESSIE - https://www.raspberrypi.org/downloads/raspbian/

## Initial OS setup after installation

Login with default user credentials:

    User: pi
    Pass: raspberry

Execute command:

    sudo raspi-config

   * Select option I18n - and update _keyboard_ settings:
      - generic 105
      - english / english
      - ctrl+alt+backspace enabled
      - hostname = _playstreamation_

_VI-Modified_ installation

    sudo apt-get install vim

_SVN client_ installation

    sudo apt-get install subversion

_daemontools_ installation

    sudo apt-get install daemontools daemontools-run

_TkImage_ library for Python 2.7 installation

    sudo apt-get install python-imaging-tk

Remove everything from _motd_ file

    sudo vim /etc/motd

## Create new user - *haso*

Execute following commands:

    sudo su -
    adduser haso
    exit

Default installation/maintenance *haso* account data:

    User: haso
    Pass: secret

### Make *haso* user a _sudoer_

Add *haso* do group *sudo*:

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

(Without this you can get `/dev/vchiq` access related error.)

    su -
    echo 'SUBSYSTEM=="vchiq",GROUP="video",MODE="0660"' > /etc/udev/rules.d/10-vchiq-permissions.rules
    usermod -aG video haso
    reboot

## Disk - using full space on SD card (MANDATORY)

### Easy way

Invoke _Expand Filesystem_ through `raspi-config`.

### Hard way (alternative, step-by-step)

From the command line or a terminal window enter the following:

    sudo fdisk /dev/mmcblk0

Then type `p` to list the partition table and you should see three partitions. If you look in the last column labeled System you should have:

     W95 FAT32
     Linux
     Linux Swap

Make a note of the start number for partiton 2, you will need this later. Though it will likely still be on the screen but just in case.

Next type `d` to delete a partition and you will then be prompted for the number of the partition you want to delete. In the case above you want to delete both the Linux and Linux swap partitions:

   * type `2`
   * then type `d` again and then type `3` to delete the swap partition.

Now you can resize the main partition - type `n` to create a new partition:

   * this new partition needs to be a primary partition so type `p`
   * next enter `2` when prompted for a partition number.

You will now be prompted for the first sector for the new partition. Enter the start number from the earlier step (the Linux partition).

Next you will be prompted for the last sector you can just hit `enter` to accept the default which will utilize the remaining disk space.

Type `w` to save the changes you have made.

Next reboot the system with the following command:

    sudo reboot

Once the system has reboot and you are back at the command line enter the following command:

    sudo resize2fs /dev/mmcblk0p2

*Note*: this can take a long time (depending on the card size and speed) be patient and let it finish so you do not mess up the file system and have to start from scratch.

Once it is done reboot the system with the following command:

    sudo reboot

You can now verify that the system is using the full capacity of the SD Card by entering the following command:

    df -h

## Screen & Video (MANDATORY)

### Basic video configuration 

IMPORTANT: This is dependent on the screen you use. This example assumes using *10" HDMI IPS screen 1024x600* (e.g. https://botland.com.pl/wyswietlacze-ips/4218-ekran-ips-10-1024x600-z-zasilaczem-dla-raspberry-pi.html). 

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

Edit `/boot/cmdline.txt` - add `quet`, and update `loglevel=3` & `console=tty3` parameters like this:

    logo.nologo dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty3 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait loglevel=3 quet</verbatim>

#### Install *fbi* application

This program displays images using the Linux framebuffer device. Supported formats: PhotoCD, jpeg, ppm, gif, tiff, xwd, bmp, png. It tries to use ImageMagick 's convert for unknown file formats.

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