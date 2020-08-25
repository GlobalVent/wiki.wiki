This page describes a standardized development setup for the raspberry pi for this project.

Additional hardware needed to bring this up:

* 16GB or larger SD card (I used a 64GB)
* Usb keyboard.
* HDMI monitor (unless you are bringing it up with the TFT display)
* Windows or MAC computer.


The following are the configuration needed to do an initial bringup
* Raspberry 3 configuration
  * HDMI  cable
  *  > 1.8 amp power supply (> 9 watts).
  * micro usb cable for power.

* Raspberry pi 4 configuration
  * mini HDMI cable or HDMI cable with mini adapter.
  * > 3 amp power supply (> 15 watts). -- (> 5 amps - 25 watts if you also power the TFT display).
  * usb C cable to for power

## Download Raspbain Desktop and burn it onto a Sim card.
Raspbian installation guide: downloaded:
https://downloads.raspberrypi.org/raspbian/images/raspbian-2020-02-14/2020-02-13-raspbian-buster.zip

then follow this
https://www.raspberrypi.org/documentation/installation/installing-images/README.md
* unzip the image downloaded above (getting the 2020-02-13-raspbian-buster-full.img file)
The site recommends using the raspberry Pi imager:
https://www.raspberrypi.org/downloads/

Downloading: https://downloads.raspberrypi.org/imager/imager.dmg

Make absolutely SURE there are not other SD cards in the system.

and installing.
* choose os:
![image](https://user-images.githubusercontent.com/38866041/78511722-fe02ef80-776c-11ea-90de-f6e76dca6d54.png)

* use custom:
![image](https://user-images.githubusercontent.com/38866041/78511729-06f3c100-776d-11ea-9926-725d147d4d07.png)

* locate the image we just downloaded above.

* choose SD

And.... hm... it does not work....
sd card shows nothing on the screen...
![image](https://user-images.githubusercontent.com/38866041/78511803-7bc6fb00-776d-11ea-998e-b049095326d7.png)


![image](https://user-images.githubusercontent.com/38866041/78511864-f42dbc00-776d-11ea-91b5-723f17583584.png)

* write

## Initial boot, ssh and Vnc configuration
* Connect up temporary monitor and keyboard to raspberry pi.
* Remove the SD card from the adapter. 
* insert into the raspberry pi with an hdmi monitor and usb keyboard attached and plug it in.

## Enable ssh and Vnc
NOTE: this configuration has way too much software in it for use as a basic controller, 
This configuration is the first experimental configuration to see if we can actually do software development on this system.

next I'm going to setup SSH and VNC for remote access..

For example rpi01.

![image](https://user-images.githubusercontent.com/38866041/78513284-6d321100-7778-11ea-8ec2-1ef68dd2f590.png)

enable ssh and vnc:
![image](https://user-images.githubusercontent.com/38866041/78671876-debfab80-78ad-11ea-9624-01de854d77e4.png)

## Configure a higher screen resolution:

after reboot, you should be able to both ssh AND use vnc with the system.

since we are now headless (no hdmi connection, the screen resoultion is a bit small).

open a terminal or ssh session:
pi@rpi01:/boot $ sudo raspi-config 

![image](https://user-images.githubusercontent.com/38866041/78513436-a3bc5b80-7779-11ea-8d27-f178718aa7d1.png)

![image](https://user-images.githubusercontent.com/38866041/78513438-ab7c0000-7779-11ea-81a1-07488b4cc154.png)

![image](https://user-images.githubusercontent.com/38866041/78513449-c2225700-7779-11ea-9a13-b1c581593c7d.png)

reboot:
pi@rpi01:/boot $ sudo reboot

## Raspberry pi is ready to use via a vnc client.

for Real VNC the configuration looks like this:
![image](https://user-images.githubusercontent.com/38866041/78704047-42130300-78d9-11ea-9d6a-498b080dfd8b.png)

for our setup we need to also disable turning off the display:

so on the rpi in a terminal screen do.

> sudo nano  /boot/cmdline.txt *
> and add
>
> consoleblank=0
> right after the rootwait
> then reboot
> 

as this was not quite enough...

and also add:
> sudo nano /etc/xdg/lxsession/LXDE-pi/autostart
>
> Add these 3 lines at the end:
> Code: Select all

> @xset s off <br>
> @xset -dpms <br>

## Enable root logins through ssh
Since root privileges are needed for accessing the I2C bus and other hardware, it's easiest to have VisualGDB deploy and run executables as root.

1. Edit /etc/ssh/sshd_config as root, and change the line starting with "PermitRootLogin..." to:
> PermitRootLogin yes
2. Restart sshd:
> sudo /etc/init.d/ssh restart

or reboot the Pi.

3. Set a root password:
> sudo passwd root

4. To run an X application as root, add with xhost.
```
pi@jpwrpi02:~ $ xhost +SI:localuser:root
localuser:root being added to access control list
pi@jpwrpi02:~ $ xhost
access control enabled, only authorized clients can connect
SI:localuser:root
SI:localuser:pi
```


Now you should be able to change your VisualGDB's remote deployment settings to deploy and run as root.