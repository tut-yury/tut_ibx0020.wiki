Here are the two simplest options for using software required for the Robotics course.

## Virtual Installation
This type of installation is absolutely safe (only one program is needed to be installed) and IS RECOMMENDED for most users.
You will need a computer with Windows, OS X or Linux operating system with 2GB of RAM and 8 GB of disk space to run the VM.
**Please make sure that virtualization extensions (named VT-x or AMD-V) are enabled in the BIOS of your computer**, otherwise you won't be able to run the VM. 
**In case VM is starting, but is extremely slow, please try the latest version of VirtualBox.**

1. Go to http://www.virtualbox.org/wiki/Downloads and download a suitable file for your platform.
At the time of writing the current version is 4.3.16. It is strongly recommended to use exactly the same version but future version will work too (additional steps might be required to re-install Guest Additions).
1. Install the VirtualBox software for your operating system.
1. Download virtual machine image from the following URL: http://biorobotics.ttu.ee/Robotics2014/IBX0020-2014.ova
1. Import it into VirtualBox:
  * File->Import appliance, then Open Appliance.
  * Browse to the OVA file you downloaded and press Open.
  * Press Next, then Import. Wait for several minutes.
1. Start your "IBX0020-2014" Virtual Machine by selecting it and pressing the Start button.
1. Username is 'user', password is ' ' (one space symbol).

## LiveUSB
This option doesn't need any installations, but requires an external drive (USB stick or memory card, your computer must be able to boot from it).
This option is especially suitable for older computers with lower specs, since it doesn't require any virtualization and the software runs natively (i.e. faster).

1 . Download ISO image from the following URL:
http://biorobotics.ttu.ee/Robotics2014/IBX0020-2014.iso

2 . Write the ISO to external drive and make it bootable (make a backup, just in case):
 * Download UNetbootin on your computer from http://unetbootin.sourceforge.net/ for your OS (i.e. Windows version, if you use WIndows)
 * Insert your external drive, wait until it is recognized and run UNetbootin
 * Select Diskimage (lower) radio button and browse to the ISO file you downloaded, press Open
 * Put the number of megabytes, that will be available to store your files ("space used to preserve files across reboots")
  * If you have 2GB drive, put 600
  * If you have 4GB drive or bigger, put 2600
 * Select the path/letter of your external drive. Make sure it is the correct one.
 * Press OK and wait for several minutes.
 * Open file syslinux.cfg on your external drive and replace its contents with the following, save faile and safely disconnect your drive: 
```
default unetbootin
label unetbootin
menu label ^Start Robotics Course
	kernel /ubnkern
	append initrd=/ubninit file=/cdrom/preseed/ubuntu.seed boot=casper quiet splash persistent --

label ubnentry0
menu label ^Install Lubuntu (permanent changes to HDD!)
kernel /casper/vmlinuz.efi
append initrd=/casper/initrd.lz file=/cdrom/preseed/lubuntu.seed boot=casper only-ubiquity  quiet splash --
```
3 . Boot from the external drive and choose "Start Robotics Course"
 * Make sure the external drive is connected and (re)start your computer.
 * Boot from external drive
  * Enter EFI/BIOS setup of your computer (usually DEL or F2) and alter boot order to make the external drive your choice. 
  * OR use Boot Menu (read from the very first boot screen which button is used to bring it up, on HP laptop, for example, press F9 multiple times while starting). 

4 . Username is 'ubuntu', password is '' (empty).

5 . To make installation identical to VM (ROS configured and can be run from commandline), run the following command and reopen terminal afterwards:
`rosdep update && echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc`

#Alternative installation
If the VM and LiveUSB options don't work for you, you can install (l)ubuntu 14.04 on your computer and use instructions from [Manual installation](Manual-installation) to download and install additional software required for the course.