# Operating system

Installation tested on a Raspberry Pi 2 (32 bit) with a fresh image of Raspberry Pi OS Lite version 11 (Debian bullseye).
```
xzcat 2022-09-22-raspios-bullseye-armhf-lite.img.xz | sudo dd of=/dev/mmcblk0 bs=4M oflag=dsync status=progress
```
After the initial configuration with `raspi-config` (setting a user password, timezone, enabling ssh, etc.), you can begin the installation process.
```
sudo apt install vim git
git clone https://github.com/ahpohl/Xiaomi-temp-humidity-monitor.git
```
# MQTT Broker

First we need to install the Mosquitto MQTT broker:
```
sudo apt install mosquitto
```
Create a file `/etc/mosquitto/conf.d/local.conf` and specify the username/password file:
```
password_file /etc/mosquitto/pwfile
```
Then create a user `mqtt` with a new password:
```
sudo mosquitto_passwd -c /etc/mosquitto/pwfile mqtt
```
Finally enable and start the mosquitto service.

# Compile and flash ESPHome

Follow the manual Linux install (https://esphome.io/guides/installing_esphome.html) as docker is not possible on a Rapsi 2 with too little ram. The ESPHome is installed into a virtual python environment to not interfere with the Debian system python packages.
```
cd Xiaomi-temp-humidity-monitor/esphome
sudo apt install python3-venv
python -m venv venv
source venv/bin/activate
```
Now download and install ESPHome into the virtual environment:
```
pip3 install esphome
```
Edit the `nodemcu.yaml` file and change the Wifi network and password to your own network credentials. Now connect the ESP device to the Raspberry Pi and compile and flash the ESPHome firmware:
```
esphome run nodemcu.yaml
```