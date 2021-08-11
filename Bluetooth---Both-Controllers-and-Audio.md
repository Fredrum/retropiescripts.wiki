We'll just do ALSA as I was informed Retropie does not do PulseAudio.    
The below instructions are a bit approximate for now.  

### 1. Install bluealsa   (maybe later we build from source)    
sudo apt install bluealsa    
export LIBASOUND_THREAD_SAFE=0    
/usr/bin/bluealsa -S &    

### 2. Fiddling the system
sudo adduser pi bluetooth    
sudo nano /etc/systemd/system/bluetooth.target.wants/bluetooth.service    
`ExecStart=/usr/lib/bluetooth/bluetoothd --noplugin=sap`    
sudo systemctl daemon-reload    
systemctl restart bluetooth    

### 3. The weird part  
Using the desktop gui or bluetoothctl Register and Pair both devices.  
You should now also be able to Connect the DS4 controller. Then,    
pkill bluetoothd  
sudo bluetoothd -P sap -n &

`bluetoothd[2264]: Bluetooth daemon 5.50`
`bluetoothd[2264]: Starting SDP server`
`bluetoothd[2264]: Excluding (cli) sap`
`bluetoothd[2264]: Bluetooth management interface 1.18 initialized`
`bluetoothd[2264]: Endpoint registered: sender=:1.9 path=/org/bluez/hci0/A2DP/SBC/Source/1`
`bluetoothd[2264]: Endpoint registered: sender=:1.9 path=/org/bluez/hci0/A2DP/SBC/Source/2`


### 4. Set up resource file for audio device.
This setup seems to only work if I have a .asoundrc matching the device I want to use.
So i have a couple and switch between them using a symbolic link.
For example,   
`pcm.!default {`  
	`type plug`  
	`slave.pcm {`  
		`type bluealsa`  
		`device "XX:XX:XX:XX:XX:XX"`  
		`profile "a2dp"`  
	`}`  
`}`  
`ctl.!default {`  
`type bluealsa`  
`}`  

### 5. Connect and listen  
I could connect to the Controller with the Desktop GUI
but only managed to connect to my airpods using command line 'bluetoothctl'

