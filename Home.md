# MQTT Setup

***

## 1. MQTT.fx
Since January 2021 MQTT.fx has moved to Softblade. The only version that is downloadable is
version [MQTT.fx 1.7.1](http://www.jensd.de/apps/mqttfx/1.7.1/).
It is a recommended and useful tool to spectate the message traffic. You don´t need it to run a MQTT-service.

## 2. Installing _mosquitto_ as MQTT-Server on a RaspberryPi
First of all it is recommended to update the Pi:
- `sudo apt-get update`
- `sudo apt-get upgrade`

After that you can install [mosquitto](https://mosquitto.org/)

- `apt-get install -y mosquitto mosquitto-clients`

To start the MQTT-service at any startup of the Pi, you have to enable it.

- `systemctl enable mosquitto.service`

After rebooting the RaspberryPi the MQTT-service should run.

## 2. Librarys
To publish or subscribe with Pyton you need the [paho-mqtt](https://pypi.org/project/paho-mqtt/) libraray.
The command to install it is 'pip install paho-mqtt'.
