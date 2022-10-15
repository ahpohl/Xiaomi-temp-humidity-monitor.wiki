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

# Compile and flash ESPHome

