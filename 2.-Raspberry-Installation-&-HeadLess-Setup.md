
# Raspberry PI 3

![Raspberry PI 3](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/raspi3.jpg?raw=true)

NOTE: The only reason why a Raspberry PI 3 is chosen, appart from its greater general characteristics, is because its built-in WIFI module. 

Other **correct** options:
1. Use an Ethernet connection.
2. Use a Raspberry PI 2 + a WIFI dongle.


# Installation & First Steps


## Installation

1. Go to: https://etcher.io/
2. Install ETCHER in your system.
3. Download latest RASPBIAN version from: https://downloads.raspberrypi.org/raspbian_latest
4. Insert a 16GB SD Card and use Etcher to save Raspbian into SDCard.
5. Please, don't insert it on Rasberry, wait!!!

## Headless Setup

1. Eject and insert again the SD Card in your PC/Laptop (NOT IN RASPBERRY) and go to "Boot" SDCard's partition.
2. Edit "wpa_supplicant.conf" file you will find in this repository with your country, SSID and WPA Password of your WIFI Connection.
3. Copy "wpa_supplicant.conf" and "ssh" files you will find in this folder to "Boot" partition.
4. Eject the SDCard and insert it on a Raspberry PI 3.
5. Power ON and wait until Raspbian is installed and connected to WIFI.
6. From another system in the same WIFI network make ssh to this raspberry using "ssh pi@raspberrypi.local". Also you can check your router admin site  and check there raspberrypi assigned IP.


## How to check your IP

1. Using your WIFI Router admind site (normally 192.168.0.1 or 192.168.1.1, or similar - Google your ISP to get more info).
2. Using Adafruit's PIFinder app. You can download it here: https://github.com/adafruit/Adafruit-Pi-Finder/releases/tag/3.0.0

![PIFinder Extracted Folder](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/PIFinderExtractedFolder.png?raw=true)

![PIFinder Start](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/PIFinderStart.png?raw=true)

![PIFinder Searching](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/PIFinderSearching.png?raw=true)

![PIFinder Found](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/PIFinderSearching.png?raw=true)

## Update your PI Software

1. Open a SSH connection (you can use PIFinder to do it, just press "SSH" bottom once it is found)
2. Do update and upgrade software (it may take some minutes) by typing:

`sudo apt-get update`
`sudo apt-get upgrade -y && sudo apt-get dist-upgrade -y`
`sudo apt-get autoremove`

![Update](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/PIFinderUpdateUpgrade.png?raw=true)

3. Set Raspberry PI parameters using raspi-config app:

`sudo raspi-config`

![raspi-config](https://github.com/Kike-Ramirez/workshop-iot-creativecodingmadrid/blob/master/Raspberry%20PI%20Headless%20Setup/images/raspiConfig.png?raw=true)

* You should configure following items: 
* Set a new hostname, for example "iotServerHome" is a good one.
* Desktop/CLI Launch. For our purposes, CLI is better.
* Always ask for user password.
* Set Locales, keyboard, Time, etc.
* Expand the filesystem to SD.