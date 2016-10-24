# Configuration of Raspberry Pi 3 as monitor for remote IP cameras

## OS installation

Default system distribution Raspbian JESSIE - https://www.raspberrypi.org/downloads/raspbian/

Default user credentials (after installation):
    User: pi
    Pass: raspberry

## Initial setup (MANDATORY)

    sudo raspi-config

   * I18n - keyboard:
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

## Create new user - *haso* (MANDATORY)

Execute following commands:

    `sudo su -`
    `adduser haso`
    `exit`

Default installation/maintenance *haso* account data:

    `User: haso`
    `Pass: secret`

## Making *haso* user a _sudoer_ (MANDATORY)

Add *haso* do group *sudo*:

    sudo adduser haso sudo

or 

    sudo usermod -a -G sudo haso

### Allow executing _sudo_ without _root password_

*Allow file modification*

    chmod 640 /etc/sudoers

*Add the line at the end of above file*

    haso ALL=(ALL) NOPASSWD: ALL

*Revert to original file permissions*

    chmod 440 /etc/sudoers

## Removing default Raspbian user (MANDATORY)
    sudo su -
    deluser pi
    rm -rvf /home/pi
    exit

## Necessary permissions for omxplayer process executed by _haso_ user(MANDATORY)

(/dev/vchiq access error)

    su -
    echo 'SUBSYSTEM=="vchiq",GROUP="video",MODE="0660"' > /etc/udev/rules.d/10-vchiq-permissions.rules
    usermod -aG video haso
    reboot

## ThightVNC for remote desktop access (OPTIONAL)

*Get Pi IP Address for remote connection (for use later)*

    `hostname -I`

*Install [TightVncServer](http://www.tightvnc.com/licensing-tvnserver.php)*

    sudo apt-get update
    sudo apt-get install tightvncserver
    tightvncserver

The first time this is run you must enter a password and verify it. No need to enter a view only password.

*Open nano (text editor) to create a file to auto start Tight VNC Server*

    sudo nano /etc/init.d/tightvncserver

*Type in the following (or [copy and paste](http://raspberrypi.stackexchange.com/questions/4474/tightvnc-copy-paste-between-local-os-and-raspberry-pi))*

    #!/bin/sh
    # /etc/init.d/tightvncserver
    # Set the VNCUSER variable to the name of the user to start tightvncserver under
    VNCUSER='pi'
    case "$1" in
     start)
       su $VNCUSER -c '/usr/bin/tightvncserver :1'
       echo "Starting TightVNC server for $VNCUSER"
       ;;
     stop)
       pkill Xtightvnc
       echo "Tightvncserver stopped"
       ;;
     *)
       echo "Usage: /etc/init.d/tightvncserver {start|stop}"
       exit 1
       ;;
     esac
     exit 0

Press Ctrl+x, then y to save and Enter to keep the same file name.

*Edit the permissions of this file to make it executable and active*

    sudo chmod 755 /etc/init.d/tightvncserver
    sudo update-rc.d tightvncserver defaults</verbatim>

*Reboot to test*

    sudo reboot


***

TODO

# Dysk - wykorzystanie pełnej pojemności karty SD (WYMAGANE)

## Easy way:

Wywołać _'Expand Filesystem'_ przez _raspi-config_

## Hard way, czyli krok-po-kroku:

   * From the command line or a terminal window enter the following
<verbatim>
   sudo fdisk /dev/mmcblk0</verbatim>

   * then type p to list the partition table and you should see three partitions. if you look in the last column labeled System you should have
<verbatim>
    W95 FAT32
    Linux
    Linux Swap</verbatim>

   * make a note of the start number for partiton 2, you will need this later. though it will likely still be on the screen (just in case).
   * next type d to delete a partition and you will then be prompted for the number of the partition you want to delete. In the case above you want to delete both the Linux and Linux swap partitions.
      * So type 2
      * then type d again and then type 3 to delete the swap partition.

   * Now you can resize the main partition - type n to create a new partition.
      * This new partition needs to be a primary partition so type p.
      * Next enter 2 when prompted for a partition number.

   * You will now be prompted for the first sector for the new partition. Enter the start number from the earlier step (the Linux partition)
   * Next you will be prompted for the last sector you can just hit enter to accept the default which will utilize the remaining disk space.
   * Type w to save the changes you have made.
   * Next reboot the system with the following command:
<verbatim>
   sudo reboot</verbatim>

   * once the system has reboot and you are back at the commandline enter the following command:
<verbatim>
   sudo resize2fs /dev/mmcblk0p2</verbatim>

*Note*: this can take a long time (depending on the card size and speed) be patient and let it finish so you do not mess up the file system and have to start from scratch.

   * Once it is done reboot the system with the following command:
<verbatim>
   sudo reboot</verbatim>

   * You can now verify that the system is using the full capacity of the SD Card by entering the following command:
<verbatim>
   df -h</verbatim>

---++ Ekran (WYMAGANE)

   * Edit =/boot/config.txt= - set following parameters:
<verbatim>
   disable_overscan=1
   framebuffer_width=1024
   framebuffer_height=600
   hdmi_group=2
   hdmi_mode=87
   hdmi_cvt=1024 600 60 3 0 0 1
   hdmi_drive=2</verbatim>

---+++ Wygaszacz ekranu - wyłączenie (WYMAGANE)

   * W pliku: =/etc/kbd/config= ustawić następujące wartości:
<verbatim>
BLANK_TIME=0
BLANK_DPMS=off
POWERDOWN_TIME=0</verbatim>

   * W pliku =/etc/rc.local= przed =exit 0= wstawić linię:
<verbatim>
/usr/bin/setterm -blank 0 -powersave off -powerdown 0

najlepiej w nast?puj?cej postaci (quiet):

sh -c '/usr/bin/setterm -blank 0 -powersave off -powerdown 0 < /dev/console > /dev/console 2>&1'</verbatim>

   * Framebuffer reset (INFORMACYJNIE)
<verbatim>
   fbset -xres 1024 -yres 600 -depth 16</verbatim>

---+++ Ekran ładowania z logo firmy (WYMAGANE)

   * Hide Raspberry Logo at boot - edit /boot/cmdline.txt - add 'logo.nologo' parameter:
<verbatim>
   logo.nologo dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait</verbatim>

   * Hide Raspberry logs at boot - edit /boot/cmdline.txt - add 'quet', 'loglevel=3' & set 'console=tty3' parameters:
<verbatim>
   logo.nologo dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty3 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait loglevel=3 quet</verbatim>

   * Install *fbi* application. This program displays images using the Linux framebuffer device.
Supported formats: PhotoCD, jpeg, ppm, gif, tiff, xwd, bmp, png.
It tries to use ImageMagick 's convert for unknown file formats.

<verbatim>
   apt-get install fbi</verbatim>

   * Copy your custom splash image to /etc/ and name it "splash.jpg" (we're actually using symbolic link here).

   * Next, create an init.d script called "asplashscreen" in "/etc/init.d/".

   * I chose "asplashscreen" with an "a" at the beginning to be sure it starts first.
<verbatim>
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
esac</verbatim>

   * Then make that script executable and install it for init mode rcS:
<verbatim>
   sudo chmod a+x /etc/init.d/asplashscreen
   sudo insserv /etc/init.d/asplashscreen</verbatim>

---++ Sieć (INFORMACYJNIE)

Konfiguracja wielu adresów IP (aliasów) pojedynczego interfejsu sieciowego:

This /etc/network/interfaces text assigns three IP addresses to eth0 (we're actually using symbolic link here).

<verbatim>
auto lo
iface lo inet loopback

auto eth0
allow-hotplug eth0
iface eth0 inet static
   address 192.168.100.198
   netmask 255.255.255.0
   gateway 192.168.100.1
   dns-nameservers 192.168.100.1

auto eth0:0
allow-hotplug eth0:0
iface eth0:0 inet static
   address 192.168.1.3
   netmask 255.255.255.0

allow-hotplug wlan0
iface wlan0 inet manual
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf</verbatim>

An alias interface should not have "gateway" or "dns-nameservers"; dynamic IP assignment is permissible.

The above configuration is the previous traditional method that reflects the traditional use of ifconfig to configure network devices.
ifconfig has introduced the concept of aliased or virtual interfaces. Those types of virtual interfaces have names of the form interface:integer and ifconfig treats them very similarly to real interfaces.

Nowadays ifupdown uses the ip utility from the iproute2 package instead of ifconfig.
The newer ip utility does not use the same concept of aliases or virtual interfaces.
However, it supports assigning arbitrary names to the interfaces (they're called labels).
ifupdown uses this feature to support aliased interfaces while using ip.

---+++ WIFI (TP-Link TL-WN725N) (OPCJONALNE)

Sterowniki: https://www.raspberrypi.org/forums/viewtopic.php?p=462982#p462982

   * Raspbian v4.1.13-v7+ #826:
<verbatim>
   wget https://dl.dropboxusercontent.com/u/80256631/8188eu-v7-20151113.tar.gz
   tar xzf 8188eu-v7-20151113.tar.gz
   ./install.sh</verbatim>

---++ Watchdog (OPCJONALNE)

The BCM2835 System on a Chip that powers the Raspberry Pi has a WDT on board. It has 20 bits and counts down every 16us for a Wto of 16 seconds. This means you have to write to the internal WTD earlier than every 16 seconds, or the WDT will fire.

   * The watchdog daemon is the simplest way for Raspbian to periodically tickle /dev/watchdog:
<verbatim>
   sudo apt-get install watchdog chkconfig
   sudo chkconfig watchdog on
   sudo update-rc.d watchdog defaults
   sudo update-rc.d watchdog enable</verbatim>

   * The watchdog daemon requires some configuration on the Raspberry Pi. Edit /etc/watchdog.conf to contain only:
<verbatim>
    watchdog-device = /dev/watchdog
    watchdog-timeout = 14
    realtime = yes
    priority = 1
    interval = 4</verbatim>

   * User space heartbeat - systemd.The great simplification of system utilities by systemd encompasses watchdog timers too. Edit /etc/systemd/system.conf and set:
<verbatim>
    RuntimeWatchdogSec=14</verbatim>

   * Kernel watchdog device. Configure the kernel to expose the watchdog device. Set the parameters to the kernel module by creating a new file /etc/modprobe.d/bcm2708_wdog.conf containing:
<verbatim>
    alias char-major-10-130 bcm2708_wdog
    alias char-major-10-131 bcm2708_wdog
    options bcm2708_wdog heartbeat=14 nowayout=1</verbatim>

   * Install the module just before it is used. The watchdog daemon on Debian allows for this in /etc/default/watchdog:
<verbatim>
    watchdog_module="bcm2708_wdog"</verbatim>

   * Finally - Start watchdog service. This sets up the internal Raspberry Pi WatchDog:
<verbatim>
   sudo modprobe bcm2708_wdog ; sudo /etc/init.d/watchdog start</verbatim>

   * Now run &ldquo;lsmod&rdquo; and look for the line in below. This verifies that the WatchDog module was loaded successfully:
<verbatim>
   bcm2708_wdog 3537 0</verbatim>

   * Check operation in the system log. Here is the module activating /dev/watchdog:
<verbatim>
    bcm2708 watchdog, heartbeat=14 sec (nowayout=1)</verbatim>

   * Here is the start of the watchdog daemon which writes the heart beats:
<verbatim>
    watchdog[]: starting daemon (5.12):
    watchdog[]: int=4s realtime=yes sync=no soft=no mla=0 mem=0
    watchdog[]: ping: no machine to check
    watchdog[]: file: no file to check
    watchdog[]: pidfile: no server process to check
    watchdog[]: interface: no interface to check
    watchdog[]: test=none(0) repair=none(0) alive=/dev/watchdog heartbeat=none temp=none to=root no_act=no
    watchdog[]: hardware wartchdog identity: BCM2708</verbatim>

---+++ Zewnętrzny układ - podłączenie pod reset (INFORMACYJNIE)

"Why do you need a external Hardware WatchDog on an Arduino or Raspberry Pi? The reason is the internal watchdog is disabled in the boot loader for the Arduino and the Raspberry Pi watchdog is unreliable and difficult to use." [[http://www.switchdoc.com/dual-watchdog-timer/][źródło]]

<img alt="DualWatchDogRaspberryPiB_bb.png" height="481" src="%ATTACHURLPATH%/DualWatchDogRaspberryPiB_bb.png" width="960" />

---++ Video streaming z kamery (INFORMACYJNIE)

*Omxplayer* is a video player specifically made for the Raspberry Pi's GPU made by Edgar (gimli) Hucek from the XBMC/Kodi project. It relies on the OpenMAX hardware acceleration API, which is the Broadcom's VideoCore officially supported API for GPU video/audio processing.

<verbatim>
   #!/bin/bash
   exec omxplayer --live --refresh --nativedeinterlace rtsp://"$1" &2>1
   exit 0</verbatim>

---+++ After omxplayer is closed the blank screen is displayed (INFORMACYJNIE)

Kill with SIGINT and not SIGKILL.
<verbatim>
   kill -2 <omxplayer.bin_pid>
</verbatim>

You can provoke the console framebuffer to be recreated with:
<verbatim>
   fbset -depth 8 && fbset -depth 16
</verbatim>

Restart xserver.
<verbatim>
   sudo service lightdm restart
</verbatim>

---+++ Application as a service (INFORMACYJNIE)

   * Install daemon tools
<verbatim>
   apt-get install daemontools daemontools-run</verbatim>

   * Create the service directory
<verbatim>
   mkdir -p /service/my-service</verbatim>

   * Create the run script
<verbatim>
   cat > /service/my-service/run <<EOF
   #!/bin/bash
   exec python /home/pi/gpio.py
   exit 0
   EOF</verbatim>

   * Make it executable
<verbatim>
   chmod 755 /service/my-service/run</verbatim>

   * Create asymlink that directory into /etc/service so daemontools automatically (re)starts it:
<verbatim>
   cd /etc/service
   ln -s /service/my-service .</verbatim>

   * After about 5 seconds your program should run. You can start/stop it using
<verbatim>
   # stop it
   $ svc -d /service/my-service

   # start it
   $ svc -u /service/my-service</verbatim>

Przykładowa struktura:

<verbatim>

/service
|-- camviewer
|   |-- run
|   &#9492;-- supervise [error opening dir]
|-- cfgviewer
|   |-- run
|   &#9492;-- supervise [error opening dir]
&#9492;-- gpio
    |-- run
    &#9492;-- supervise [error opening dir]

/etc/service/
|-- service-camviewer -> /service/camviewer
|-- service-cfgviewer -> /service/cfgviewer
&#9492;-- service-gpio -> /service/gpio

</verbatim>

---++ GPIO - zapalanie diody, czyli heartbeat dla zewnętrznego watchdog-a (INFORMACYJNIE)

<img alt="gpio-numbers-pi2.png" height="238" src="%ATTACHURLPATH%/gpio-numbers-pi2.png" width="800" />

<verbatim>

   import RPi.GPIO as GPIO
   import time

   GPIO.setmode(GPIO.BCM)

   GPIO.setup(17, GPIO.OUT)
   GPIO.setup(18, GPIO.OUT)

   while True:
      GPIO.output(17, True)
      GPIO.output(18, False)
      time.sleep(1)
      GPIO.output(17, False)
      GPIO.output(18, True)
      time.sleep(1)

</verbatim>

---++ Update/Upgrade systemu (INFORMACYJNIE)

---+++ Updating Packages

<verbatim>
sudo apt-get update && sudo apt-get upgrade
</verbatim>

This updates the package list and upgrades all the packages. You can use the -y flag if you hate typing yes. After the kernel and all packages are upgraded, this command should show you:
<verbatim>
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded
</verbatim>

---+++ Updating the Kernel

<verbatim>
sudo apt-get update && sudo apt-get -y dist-upgrade
</verbatim>

This upgrades your linux kernel distribution. These are regularly released. You can see which version you have by running:
<verbatim>
uname -a
</verbatim>

---+++ Updating the Firmware

<verbatim>
sudo rpi-update
</verbatim>

This upgrades the firmware as long as you have the Hexxeh script downloaded. It and instructions can be found here:
[https://github.com/Hexxeh/rpi-update]

---+++ Updating OMXplayer

[[http://omxplayer.sconde.net/][Get the latest build here.]]

<verbatim>
apt-get install libpcre3 fonts-freefont-ttf
apt-get install fbset
wget http://omxplayer.sconde.net/builds/omxplayer_x.x.x~gitxxxxxxxx~xxxxxxxx_armhf.deb
dpkg -i omxplayer_x.x.x~gitxxxxxxxx~xxxxxxxx_armhf.deb 
</verbatim>

---++ Bluetooth [OPCJONALNE]

   * Install BT manager:

    =sudo apt-get install bluetooth bluez-utils blueman=

   * This will install all necessary software. Than type..

    =lsusb=

   * The result will be something like this:
      Bus 001 Device 001: ID 0000:0000 Vendor Desc.
      Now you have to find the correct device. When you found it, copy the ID without colon and write it into the /sys/bus/usb/drivers/btusb/new_id. In my case it was like:

    =echo &ldquo;0b05 17cb&rdquo; &gt;&gt; /sys/bus/usb/drivers/btusb/new_id=

   * or (by the way don&rsquo;t copy it, write it by yourself)

    =echo &ldquo;0b05 17cb&rdquo; &gt; /sys/bus/usb/drivers/btusb/new_id=

   * Now we will use a tool called modprobe which allows us to load modules on our running system.

    =modprobe -v btusb=

   * Almost done! Just edit the config with nano (save= crtl+o ; quit= crtl+c)&hellip;

    =sudo vim /etc/default/bluetooth=

   * &hellip; and copy the few lines below

    =HID2HCI _ENABLED=0
    HID2HCI _UNDO=0
    HIDD_ENABLED=1=

   * Restart bluetooth and you are ready to go!

    =sudo invoke-rc.d bluetooth restart=
<verbatim>
# bluetoothctl 
[NEW] Controller 00:10:20:30:40:50 pi [default]
[bluetooth]# agent KeyboardOnly 
Agent registered
[bluetooth]# default-agent 
Default agent request successful
[bluetooth]# scan on
Discovery started
[CHG] Controller 00:10:20:30:40:50 Discovering: yes
[NEW] Device 00:12:34:56:78:90 myLino
[CHG] Device 00:12:34:56:78:90 LegacyPairing: yes
[bluetooth]# pair 00:12:34:56:78:90
Attempting to pair with 00:12:34:56:78:90
[CHG] Device 00:12:34:56:78:90 Connected: yes
[CHG] Device 00:12:34:56:78:90 Connected: no
[CHG] Device 00:12:34:56:78:90 Connected: yes
Request PIN code
[agent] Enter PIN code: 1234
[CHG] Device 00:12:34:56:78:90 Paired: yes
Pairing successful
[CHG] Device 00:12:34:56:78:90 Connected: no</verbatim>

***

***

***

***
