# Development Notes

## Hardware Recipe
* Raspberry Pi Zero W v1.3, £15.
* SanDisk Ultra 32 GB microSDHC card. £6
* OV5647 5MP Raspberry Pi Camera Module - fish eye 160° FoV lens, £14. 
* 3V/5V 18650 Twin Battery Shield, £5.
* 2x 18650 batteries (LG or Samsung) 3500mAh. £13.50.
* 3D printed case, velcro, Neoprene alternative to 3D printing. 
* switch(es), power wires, 

## Software
[[MVP build]] of image utilities and directory structure.   
* Raspberry Pi OS (Legacy) Lite - `lsb_release -a` :Raspbian GNU/Linux 11 (bullseye).
* raspi-btop .deb package.
* `apt install gpac` for MP4Box conversion. 
* `vcgencmd` for graceful shutdown on undervoltage, https://www.raspberrypi.com/documentation/computers/os.html#vcgencmd
* WebadminUI
    * Personalise hostname to deconflict several in one household.
    * Blank previous. 
    * Convert to viewable mp4. 
    * Download video.
    * List videos (preview?). 
    * Convert to motion usage for petcam etc. 

_Consider adding ZeroTier. Away from your home WiFi, the Pi Zero W can be configured to default to your phone hotspot. It then can be connected to using a ZeroTier assigned static IP address. If so, add your hotspot SSID & passphrase using `sudo raspi_config` System > Wireless LAN._ 

## Mounting Position
* Front of cockpit on a pod harness. Least potential for line snag. Can be placed once in flight too. The bulky batter pack can be left in the cockpit leaving the slim camera and Pi exposed. Velcro plus line and small karabiner to secure. Or use a food bag clip to secure onto the lip of your cockpit. 
* Knee on an open harness. Partially blocked view by any front reserve / cockpit. 
* No helmet mounts, the lens can't see the hands and could catch a line.
* Toe on a pod harness is the best view but with obvious danger. 
* Rear fairing. Mostly a good view although impeded by the pilot's helmet. The lightweight camera & Pi unit can be split off from the heavier battery pack which can be wired to in the rear compartment. 

## Missing Components
* RTC & coin cell for time & date. It would add bulk and build complication. Instruct to turn on RPi Zero at home and use NTP.
* Inertial Measurement Unit (MPU-6050 IMU is a 3-axis accelerometer and 3-axis gyroscope sensor). Again, this brings build complication and then benefit is questionable. Of what benefit would the data be? We collect some of what's needed from tracklogs, see below. 
* GPS. High power draw would demand bigger batteries. Most pilots fly with one, ocasionally two tracklogs recording. 
* Microphone. A nice to have to pickup noise from the wing, but if we can see it certainly not critical. 

## Observations
Uptime whilst idle, >13 hours. <br>
720p square at 15fps is 10MB / minute, 600MB / hour, 2.4GB / long flight. ~3 threads & 2% to 3% CPU (less than raspi-btop).<br>

## First setup 
* Personalise
* Register on WiFi.

## To Do
* Turn off Bluetooth. https://linuxconfig.org/how-to-check-bluetooth-status-on-raspberry-pi
* Turn off wifi if cannot connect for 5 minutes. 
* Turn off HDMI if not booted with it. 
* Analyse power use (http://raspi.tv/2017/how-much-power-does-pi-zero-w-use).
* Video recording with restart. 
* auto stop detection method.
* Start recording button monitor script.
* Create minimal install. 
* Custom image creation. https://opensource.com/article/21/7/custom-raspberry-pi-image
* Bring down the £53.50 cost - Ali bulk order.
* Orderly shutdown. Timed & double click. 
* Webserver to download videos. Also manage functions.
* Low voltage detect & shutdown.