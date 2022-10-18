# Operating system

Installation tested on Raspberry Pi OS Lite version 11 (Debian bullseye). Minimum Hardware requirement is a Raspberry Pi 3 (64 bit) due to TimescaleDB not being 32 bit compatible.

```
xzcat 2022-09-22-raspios-bullseye-armhf-lite.img.xz | sudo dd of=/dev/mmcblk0 bs=4M oflag=dsync status=progress
```
After the initial configuration with `raspi-config` (setting a user password, timezone, enabling ssh, etc.), you can begin the installation process.
```
sudo apt install vim git
git clone https://github.com/ahpohl/Xiaomi-temp-humidity-monitor.git
```
# MQTT Broker

Install the Mosquitto MQTT broker:
```
sudo apt install mosquitto
```
Create a file `/etc/mosquitto/conf.d/local.conf`, specify the username/password file and listen on all interfaces port 1883:
```
listener 1883
password_file /etc/mosquitto/pwfile
```
Create a user `mqtt` with a new password:
```
sudo mosquitto_passwd -c /etc/mosquitto/pwfile mqtt
```
Enable and start the mosquitto service.

# Xiaomi Cloud Tokens Extractor

Before we can collect temperature and humidity values from the Xiaomi temp/humidity monitor, we need to extract the bind key. The bluetooth low energy payload we want to receive is encrypted and can only be read with the correct cryptographic key. The first step is to connect the thermometer to the Xiaomi Cloud using a mobile phone and the [Xiaomi Home](https://apps.apple.com/de/app/xiaomi-home-xiaomi-smarthome/id957323480) App. Once the device is added to the Xiaomi cloud and communication with the sensor established, the bind key has been generated and can be retrieved using the [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor).

```
git clone https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor
```
Install the token extractor into a python virtual environment:
```
cd Xiaomi-cloud-tokens-extractor
python -m venv venv
source venv/bin/activate
sh run.sh
```
Run the token extractor and enter your Xiaomi account credentials:
```
   NAME:     Piano
   ID:       blt.3.129q2e69ke000
   BLE KEY:  fe39106baeedb7c801e3d63c4396f97e   <- bind key
   MAC:      A4:C1:38:8C:34:B7                  <- mac address
   IP:       62.224.162.22
   TOKEN:    dfcdafab120da1a7227c01b4
   MODEL:    miaomiaoce.sensor_ht.t2
```
Save the bind key and the mac address for later use.

# Compile and flash ESPHome

Follow the [manual Linux install](https://esphome.io/guides/installing_esphome.html) as docker is not possible on a Rapsi 2 with too little ram. The ESPHome is installed into a virtual python environment to not interfere with the Debian system python packages.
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
Before you can compile and flash the ESPHome firmware, you need to edit the `nodemcu.yaml` device configuration file.
* change the Wifi network and password to your own network credentials
* enter the IP address of the Raspberry Pi after `broker:` and the MQTT credentials
* enter the bind key and mac address of the Xiaomi device extracted above in the `sensor:` section

Now connect the ESP device to the Raspberry Pi and compile and flash the ESPHome firmware:
```
esphome run nodemcu.yaml
```
Check that the ESP device has found the Wifi network and successfully connected to the network and the MQTT broker. There is also a web interface at [http://nodemcu](http://nodemcu), which shows the received values and the device log output. After 10 minutes (latest) the temp/humidity values should populate the initially empty table.

# Database Setup

Most of the steps described next are very similar to the database setup I use for my utility meters ([electricity](https://github.com/ahpohl/smartmeter), [gas](https://github.com/ahpohl/gasmeter), [solar](https://github.com/ahpohl/solarmeter) and [water](https://github.com/jomjol/AI-on-the-edge-device)) and the setup is described [here](https://github.com/ahpohl/smartmeter/wiki/Database-setup). I am going to describe briefly what needs to be done for ESPHome in the following section.

## Package Installation

Install PostgreSQL database server, client and the pg_cron extension:
```
sudo apt install postgresql postgresql-13-cron
```
TimescaleDB is not available in Debian Bullseye, but .deb packages for Debian and Ubuntu are maintained by TimescaleDB.

As root run:
```
echo "deb https://packagecloud.io/timescale/timescaledb/debian/ $(lsb_release -c -s) main" > /etc/apt/sources.list.d/timescaledb.list
wget --quiet -O - https://packagecloud.io/timescale/timescaledb/gpgkey | apt-key add -
apt update
apt install timescaledb-2-postgresql-13
```
Open the configuration file `/etc/postgresql/13/main/postgresql.conf` and enable the `timescaledb` and `pg_cron` extensions 
```
shared_preload_libraries = 'timescaledb,pg_cron'        # (change requires restart)
cron.database_name = 'pg_cron'
```
Add `listen_addresses = '*'` in the CONNECTIONS AND AUTHENTICATION section. This instruct the server to listen on all network interfaces. Enable and start the `postgresql` service.

## Database Schema

Create a new database `esphome` and add a role named `mqtt`.
```
sudo -u postgres psql -U postgres -c "CREATE DATABASE esphome"
sudo -u postgres psql -U postgres -c "CREATE USER mqtt WITH PASSWORD 'your secure password';"
```
The schema files are located in the `postgres` folder and need to be processed in order:
```
sudo -u postgres psql -U postgres < sensors.sql
sudo -u postgres psql -U postgres < sensor_devices.sql
sudo -u postgres psql -U postgres < sensors_aggreagate.sql
sudo -u postgres psql -U postgres < sensors_views.sql
```
Create the `pg_cron` database and enable cron jobs to automatically keep the materialized views up-to-date:
```
sudo -u postgres psql -U postgres -c "CREATE DATABASE pg_cron"
sudo -u postgres psql -U postgres < pg_cron.sql
```
Verify that the database tables, views and cron jobs have been created successfully:
```
sudo -u postgres psql -U postgres < verify.sql
```

# Node-RED

Due to a bug in the .deb package we cannot install Node-RED by just doing the usual `apt install nodered`. Instead we need a manual install for the Raspberry Pi as described on the Node-RED [getting started](https://nodered.org/docs/getting-started/raspberrypi) guide:
```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered) --node18 --nodered-user=$USER
```
Install the extra PostgreSQL client node. Although it is easy to install additional nodes with the palette manager in the web gui, it is also possible to install nodes directly with npm. Go to your node-red user directory `~/.node-red/node_modules` and run
```
npm install @digitaloak/node-red-contrib-digitaloak-postgresql 
```
Enable and start the `nodered` service. Go to `http://<hostname>:1880` and open the Node-RED web interface. Import the `node-red/sensors.json` via command line or copy/paste the json code into the flow import dialog in the gui:
```
curl -X POST http://localhost:1880/flows -H 'content-type: application/json' -d @sensors.json
```
The sensors flow looks like this:
![Fig: Node Red flow screenshot](images/node-red-sensors-flow.png)

Now we have to enter the MQTT and PostgreSQL credentials:
* Click on the `+/sensor/+/state` MQTT node, edit the MQTT server connection by clicking on the pen icon and enter the user "mqtt" and the password under the security tab. Click done.
* Click on the `postgresql` node, edit the server connection and enter the user "mqtt" and the password "mqtt" (or whatever you have chosen in the database setup section). Click done
* Hit the big red deploy button and load the new config

At this point the payload from the Xiaomi temp/humidity sensor should be flowing from the MQTT nodes to the postgresql node and inserted into the `esphome/live` table. You can verify the data flow by enabling the debug nodes and watch the debug tab for errors.

# Grafana

To install Grafana, we follow the instructions for Raspberry Pi on the Grafana [website](https://grafana.com/tutorials/install-grafana-on-raspberry-pi/):
```
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install grafana
```
Follow the next steps:
1. Enable and start the `grafana-server` service. 
2. Open a browser and go to `http://<hostname>:3000`.
3. Log in to Grafana with the default username admin, and the default password admin.
4. Change the password for the admin user when asked.

## Configuration

Configure the data source and import the dashboards: Configuration -> Data Sources -> Add Data Source -> PostgreSQL

Enter the following details:
* Name: ESPHome
* Host: localhost:5432
* Database: esphome
* User: mqtt
* Password: mqtt (or whatever you have chosen)
* TLS/SSL Mode: disable
* PostgreSQL Version: 13
* TimescaleDB: enabled

Click save & test

## Import Dashboards

Dashboards -> Import -> Upload Json File (or paste json into text field)

The following dashboards are available:
* `live-data.json`: live data filtered by location (temp, humidity, battery level, signal strength)
* `history.json`: daily and monthly temp/humidity averages filtered by location, month and year