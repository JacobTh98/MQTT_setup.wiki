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
The command to install it is 
- `pip install paho-mqtt`.

## 3. Publish and Subscribe
To _publish_ or _subscribe_ to a _topic_, you can now use the scripts I provided in this repository:
- **mqq_subscribe.py**
- **mqq_subscribe.py**

The only thing you have to add is the IP.
You get it with the command on: 
- Linux: `ifconfig`
- Windows: `ipconfig` or `netstat` 

And the standart port `1883`.

## 4. Node-Red
It is possible to visualise and spectate the data traffic with [Node-Red](https://nodered.org/)

To install and run it is even possible to use the same Pi as for the MQTT-service.
Running the following command will download and run the script. 
If you want to review the contents of the script first, you can view it on [Github](https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered).
- `bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`

The following commands are provided to work with the service:

- `node-red-start` - this starts the Node-RED service and displays its log output. Pressing Ctrl-C or closing the window does not stop the service; it keeps running in the background
- `node-red-stop` - this stops the Node-RED service
- `node-red-restart` - this stops and restarts the Node-RED service
- `node-red-log` - this displays the log output of the service

You can also start the Node-RED service on the Raspberry Pi OS Desktop by selecting the Menu -> Programming -> Node-RED menu option.
If you want Node-RED to run when the Pi is turned on, or re-booted, you can enable the service to autostart by running the command:
- `sudo systemctl enable nodered.service`

To open the dashboard or browsing from another machine you should use the hostname or IP-address of the Pi: 
`http://<hostname>:1880`. 
You can find the IP address also by running `hostname -I` on the Pi.
