Steps to recreate a useable OS &configuration for testing. 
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
    1. `sudo apt install tmux vim gpac -y` (pulls 150MB!). 
    1. Test with `MP4Box -v`, then `libcamera-hello` and ` vcgencmd get_throttled`. 
    1. `curl -sSfL https://raw.githubusercontent.com/mapi68/raspi-btop/master/raspi-btop-install | bash`
1. Add the Web Server.
    1. `sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl`<br>
    `curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg`<br>
    `curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list`<br>
    `sudo apt update`<br>
    `sudo apt install caddy`<br>
    `sudo mkdir -p /var/www/localhost`
1. And set up.
    1. `sudo vim /etc/caddy/Caddyfile` and insert:
````{verbatim}
:80 localhost:80 {
    root /var/www/localhost
    gzip
}
````


    1. `sudo vim /var/www/localhost/index.html`
````{verbatim}
<h1>This is a test for MuninnFDR</h1>
````


    1. 


