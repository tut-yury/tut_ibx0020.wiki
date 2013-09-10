Here are the two simplest options for using software required for the Robotics course.

Both VM(.ova) and LiveUSB(.iso) files were updated on 10.09.2013. If you downloaded the files before this date, you can re-download the one you used or run the following command to upgrade your system:
```bash
sudo apt-get update && sudo apt-get dist-upgrade && sudo apt-get update \
&& sudo apt-get install ros-hydro-openni-launch linux-image-generic-lts-raring
```

## Virtual Installation
This type of installation is absolutely safe (only one program is needed to be installed) and IS RECOMMENDED for most users.
You will need a computer with Windows, OS X or Linux operating system with 2GB of RAM and 8 GB of disk space to run the VM.

1. Go to http://www.virtualbox.org/wiki/Downloads and download a suitable file for your platform.
At the time of writing the current version is 4.2.16. It is strongly recommended to use exactly the same version but future version will work too (additional steps might be required to re-install Guest Additions).
1. Install the VirtualBox software for your operating system.
1. Download virtual machine image from the following URL: http://biorobotics.ttu.ee/Robotics2013/RoboticsCourse2013.ova
1. Import it into VirtualBox:
  * File->Import appliance, then Open Appliance.
  * Browse to the OVA file you downloaded and press Open.
  * Press Next, then Import. Wait for several minutes.
1. Start your "Robotics2013" Virtual Machine by selecting it and pressing the Start button.
1. Username is 'user', password is ' ' (one space symbol).

## LiveUSB
This option doesn't need any installations, but requires an external drive (USB stick or memory card, your computer must be able to boot from it).
This option is especially suitable for older computers with lower specs, since it doesn't require any virtualization and the software runs natively (i.e. faster).

1. Download ISO image from the following URL:
http://biorobotics.ttu.ee/Robotics2013/RoboticsCourse2013.iso
1. Write it to external drive (it is possible that you will loose data on it, so make a backup) 
 * Download UNetbootin from http://unetbootin.sourceforge.net/ for your OS
 * Insert your external drive, wait until it is recognized and run UNetbootin
 * Select Diskimage (lower) radio button and browse to the ISO file you downloaded, press Open
 * Put the number of megabytes, that will be available to store your files ("space used to preserve files across reboots")
  * If you have 2GB drive, put 600
  * If you have 4GB drive, put 2600
  * If you have 6GB drive or bigger, put 4096
 * Select the path/letter of your Drive. Make sure it is the correct one.
 * Press OK and wait for several minutes.
 * Safely disconnect your drive.
1. Boot from the external drive
 * Make sure the external drive is connected and (re)start your computer.
 * Boot from external drive
  * Enter EFI/BIOS setup of your computer (usually DEL or F2) and alter boot order to make the external drive your choice. 
  * OR use Boot Menu (read from the very first boot screen which button is used to bring it up, on HP laptop, for example, press F9 multiple times while starting). 
1. Username is 'ubuntu', password is '' (empty).
1. If you wish to install Ubuntu permanently into your drive, you can do it by clicking Install Ubuntu 12.04 lts shortcut on LiveUSB desktop or by choosing the appropriate option form LiveUSB boot menu.

#Alternative installation
If the VM and LiveUSB options don't work for you, you can install (x)ubuntu 12.04 on your computer and use instructions from [Manual installation](Manual-installation) to download and install additional software required for the course.

If you have a previously installed Ubuntu with ROS Hydro, please make sure that you updated your packages after Sep 9, 2013.