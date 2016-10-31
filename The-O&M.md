## Operation and Maintenance

### Default IP address of the RPi

It should be displayed on startup (on system information screen)

   * address: `192.168.1.188 (ip_address_of_system)`
   * netmask: `255.255.255.0`

### Changing IP address of monitor and cameras

   * URL: `ip_address_of_system:8080/config/`

### Setting/changing serial number

   * URL: `ip_address_of_system:8080/config/service`
   * admin pass: `secret`

*NOTE:* This password can be changed by editing following file and replacing value of constant `ADMIN_PASS`.

    camviewer/cfgviewer/cfgpanel/constants.py`

### Remote access (for maintenance) through SSH

   * host: `192.168.100.199` (or `ip_address_of_system` - displayed on the system information screen at startup)
   * user: `haso` (if default used)
   * pass: `secret`