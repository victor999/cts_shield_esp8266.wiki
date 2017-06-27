Welcome to the cts_shield_esp8266 wiki!

# Wi-fi configuration

The fresh started device from factory creates access point with name "AutoconnectAP". User connects to access point with mobile phone, opens internet explorer and go to the default IP (192.168.4.1). Configuration page opens and user can choose wi-fi network to connect (and enter WiFi password if needed). Since WiFi network is chosen, device remembers it and connects to it always (no access point created - device connects automatically upon starting). When chosen network does not exists anymore, the process started again.

# Device configuration
When device started and connected to the WiFi - it displays on the screen own IP for the short time. User opens a browser on the PC or phone and types this IP. Example: http://192.168.1.63

Configuration web page is opened and parameters can be set.

Http address: address, where emoncms installed. Example: openenergymonitor.org

Write API: Write API code. It can be taken from your emoncms account

Voltage: voltage for power calculating. Example: 230

# Firmware update
Enter to DEVICE_IP/firmware. Example: http://192.168.1.63/firmware

User: admin
Password: admin

You can upload a new firmware and device will write it and reboot.

