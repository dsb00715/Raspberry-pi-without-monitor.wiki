Welcome to the Raspberry-pi-without-monitor wiki!
# Here We will learn to user Raspberry pi without Monitor and keyboard for the first time.
First of all, visit [Download Raspberry Pi Software](https://www.raspberrypi.org/downloads/) and Follow along steps mentioned here [How to Install OS on memmory card](https://www.raspberrypi.org/learning/software-guide/)
* ## Make sure to format SD card with [SD card formatter](https://www.sdcard.org/downloads/formatter_4/) and then please check whether the format is FAT32 or not. 
* ## Now, Download the software as per the above tutorial and extract it into the memory card via either [Rufus](https://rufus.akeo.ie/) or [Win32 Disk Manager](https://sourceforge.net/projects/win32diskimager/) or [Etcher](https://etcher.io/). 
* ## Now go to the folder in the memory card where all the files are listed and create a blank text file named 'ssh'.
* ## Go ahead and safely remove the memory card from the system.
* ## Connect memory card into raspberry pi and connect power supply plus ethernet cable from Router.
* ## Download [Putty ](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and open it.
* ## Go to your router setting and note the IP address of the Raspberry Pi.
* ## Write IP address as a hostname and connect, click yes when asked about confirmation, write pi as username and raspberry as a password. 
* ## now run commands `sudo apt-get update` and `sudo apt-get upgrade` first, then run the command, `sudo apt install xrdp`.
* ## after successful installation, you can now use window's Remote Desktop to connect with raspberry pi and that's really a better way also to operate GUI of the raspberry pi.

