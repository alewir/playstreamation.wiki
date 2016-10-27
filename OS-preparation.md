## Operating System installation

Using Raspberry Pi default distribution Raspbian OS.

For the moment of creating this instruction it is *JESSIE* (`2016-09-23-raspbian-jessie.img`) from https://www.raspberrypi.org/downloads/raspbian/

## Initial OS setup after installation

Log in with default user credentials:

    User: pi
    Pass: raspberry

Execute setup tool:

    sudo raspi-config

   * Update settings:
      - _Expand Filesystem_
      - hostname = _playstreamation_
      - set correct timezone and locale
      - disable automatic logging in as `pi` user
      - select option of logging in to CLI

_VI-Modified_ installation

    sudo apt-get install vim

Remove everything from _motd_ file

    sudo vim /etc/motd

Press `d` so many times as necessary until file is empty, then press `escape` and type `:wq` and confirm it with `enter`.

### Create new user - *haso*

*NOTE:* Before using `su -` root password needs to be set with `sudo passwd` command.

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

*NOTE:* in version after 10.2016 there is a new file `/etc/sudoers.d/010_pi-nopasswd` used instead of `/etc/sudoers`.

*Allow file modification*

    sudo chmod 640 /etc/sudoers

*Add the line at the end of above file*

    haso ALL=(ALL) NOPASSWD: ALL

*Revert to original file permissions*

    sudo chmod 440 /etc/sudoers

### Remove default Raspbian user

Log out and log in again as *haso* user.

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

_ZeroMQ_ inter-process communication queue (requires `libsodium` library) for buttons event orchestration - [detailed installation instruction](https://github.com/alewir/playstreamation/wiki/ZeroMQ)

## Screen & Video

### Basic video configuration 

*NOTE:* This will be dependent on the screen you use. This example assumes using *10" HDMI IPS screen 1060x600* (e.g. https://botland.com.pl/wyswietlacze-ips/4218-ekran-ips-10-1024x600-z-zasilaczem-dla-raspberry-pi.html - *NOTE:* there is an error in resolution description on store page).

Following settings were verified and work with standard FullHD HDMI monitors to - just lowering it's resolution so that playing 4 streams at once becomes possible. (When using default setting there is screen flickering but there mostly is just a black screen visible.)

Edit `/boot/config.txt` and set following parameters (change existing or add as new if were not present):

    disable_overscan=1
    framebuffer_width=1060
    framebuffer_height=600
    hdmi_group=2
    hdmi_mode=87
    hdmi_cvt=1060 600 60 3 0 0 1
    hdmi_drive=2
    gpu_mem=256

*NOTE:* Allocating 256MB of GPU mem allows playback of 4 streams in up to HD resolution (not Full HD).

### Disabling screen saver

Edit file `/etc/kbd/config` and set values:

    BLANK_TIME=0
    BLANK_DPMS=off
    POWERDOWN_TIME=0

Edit `/boot/cmdline.txt` and add `consoleblank=0` parameter like this:

    dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait plymouth.ignore-serial-consoles consoleblank=0

### Loading screen related setup

#### Hide Raspberry Logo at boot

Edit `/boot/cmdline.txt` and add `logo.nologo` parameter like this:

    logo.nologo dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait plymouth.ignore-serial-consoles consoleblank=0

#### Hide Raspberry log output information at boot

Edit `/boot/cmdline.txt` - add `quiet` and `loglevel=3` and update & `console=tty3` parameters like this:

    logo.nologo dwc_otg.lpm_enable=0 console=serial0,115200 console=tty3 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait quiet plymouth.ignore-serial-consoles consoleblank=0 loglevel=3

## External Watchdog - connected to Raspberry Pi `reset pin` (OPTIONAL)

"Why do you need a external Hardware WatchDog on an Arduino or Raspberry Pi? The reason is the internal watchdog is disabled in the boot loader for the Arduino and the Raspberry Pi watchdog is unreliable and difficult to use." (source: http://www.switchdoc.com/dual-watchdog-timer).

Check also internal Watchdog description [in here](https://github.com/alewir/playstreamation/wiki/Useful-information).