* #### [Edison Board Setup](https://github.com/jvnr77/iotsensing/wiki/Edison-Board-Setup)

* #### Windows SCP command [1.Download](http://winscp.net/download/winscp576setup.exe)             [2.Tutorial](http://rexstjohn.com/use-win-scp-to-copy-files-to-intel-edison/)

* #### Putty Setup
**COM setup** 1.Connect type: Serial; 2. Serial line (e.g. COM12); 3. Speed: 115200.   
**Wifi setup** 1. Connect type: SSH; 2. Host Name: (Device IP Address); 3. Port: 22.

* #### Linux startup command   
Edison login: root   
Password: *******   
root@Edison:~# systemctl start iotkit-agent   

* #### Stream registeration command   
Example:Temperature ---- iotkit-admin register temp temperature.v1.0 (You have to create temperature.v1.0 category at [link](https://dashboard.us.enableiot.com/ui/dashboard#/account) first)