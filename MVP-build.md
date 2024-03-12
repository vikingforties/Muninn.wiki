Steps to recreate a useable OS &configuration for testing for [[Muninn FDR]]. 
1. Raspberry Pi Imager to flash micro SD card. 
    1. Select Raspberry Pi Zero Device.
    1. Choose OS - Raspberry Pi OS (other).
    1. Legacy, 32-bit Lite 
    1. Next & Edit Customisation Settings
    1. Hostname: MuninnFDR, Usr & pwd: muninn, WiFi SSID/Credentials & locale as appropriate.
    1. Save settings & Yes. Yes to Erase all data. 
    1. Transfer to the Pi Zero W and boot. 
1. Tricky connect bit for prep, it should show up as `MuninnFDR.local` on your home router. 
    1. Connect with PuTTY or other ssh terminal application. 
    1. `sudo apt update && sudo apt upgrade -y`
    1. `sudo apt install tmux gpac -y` (pulls 118MB!). 
    1. Test with `MP4Box -v`, then `libcamera-hello` and ` vcgencmd get_throttled`. 
    1. `curl -sSfL https://raw.githubusercontent.com/mapi68/raspi-btop/master/raspi-btop-install | bash`
    1. `echo -e "\nalias ll='ls -la'" >> .bashrc`
1. Add the Web Server & PHP.
    1. `sudo apt install apache2 -y`
    1. `sudo chown muninn /var/www/html`
    1. `sudo apt install php libapache2-mod-php -y`
    1. Test by creating test.php containing `` and viewing. 
1.  Enable glamor acceleration with `sudo raspi-config`, choose Advanced Options, Glamor and Yes. Now enable Legacy Camsera mode, Display & Enable Legacy Camera. Quit raspi-config and let it reboot.