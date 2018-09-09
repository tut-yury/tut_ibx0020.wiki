# Manual (native) installation
Before proceeding you need to have a clean (x|l)ubuntu install and internet connection.
Only LTS versions 14.04 (trusty) and 18.04 (bionic) are supported, but everything should work fine also on intermediate versions, although, none on non-LTS were tested.

There are several options to install (x|l)ubuntu on your computer (choose 64-bit version for computers running Windows 8/10 or OS X):

If you are a PC/Mac user, you can choose one of the following:
* Windows 10/8/7/Vista/XP: Use your internal HDD/SSD and "Install ubuntu alongside Windows 8" - this will resize your Windows 8 partition and create an additional partitions. Please use at least 12GB + your RAM size when asked to decide how much space is needed.
* Windows 10/8/7/Vista/XP: Install ubuntu on an external drive (USB flash, HDD, SD-card, at least 16GB is recommended, 8GB is the absolute minimum. DATA WILL BE DELETED COMPLETELY FROM THE EXTERNAL DRIVE!)
* Windows 7/Vista/XP: Use the [http://www.ubuntu.com/download/desktop/windows-installer WUBI installer] to install ubuntu as a program into your Windows system (16GB free space should suffice).
* OS X: Use boot camp to create partition "for windows" and use its space to install ubuntu.

If you are a Linux user, probably you already know how to partition your drive and install ubuntu, alternatively, you can install/compile ROS on you favorite distribution using [http://wiki.ros.org/ROS/Installation these instructions].

Approximately 2-3GB of data will be transferred during installation and initial runs of different simulators.

Be advised, that the native installation (except for WUBI installer option) can result in unrecoverable data loss. Proceed only if you know what you are doing.

The preferred, safest and fastest way is to use the pre-configured virtual machine image, as described in [[Installation]].

## General packages installation
```bash
sudo apt-get -y install dkms htop mesa-utils build-essential git
```
## ROS Melodic installation (for 18.04+)
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu '`lsb_release -cs`' main" > /etc/apt/sources.list.d/ros-latest.list' \
&& wget http://packages.ros.org/ros.key -O - | sudo apt-key add - \
&& sudo apt-get update \
&& sudo apt-get -y install ros-melodic-stage-ros ros-melodic-ros ros-melodic-rosbridge-suite \
ros-melodic-navigation ros-melodic-image-pipeline \
ros-melodic-visualization-tutorials ros-melodic-ros-tutorials ros-melodic-geometry-tutorials ros-melodic-common-tutorials ros-melodic-urdf-tutorial \
ros-melodic-diagnostics ros-melodic-filters ros-melodic-laser-pipeline ros-melodic-geometry ros-melodic-pluginlib \
ros-melodic-vision-opencv ros-melodic-perception-pcl ros-melodic-rqt-common-plugins ros-melodic-actionlib \
ros-melodic-rqt-robot-plugins ros-melodic-image-common ros-melodic-dynamic-reconfigure ros-melodic-image-transport-plugins \
ros-melodic-nodelet-core ros-melodic-octovis \
&& sudo rosdep init && rosdep update && echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc \
&& curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg \
&& sudo install -o root -g root -m 644 microsoft.gpg /etc/apt/trusted.gpg.d/ \
&& sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list' \
&& sudo apt-get install -y apt-transport-https \
&& sudo apt-get update \
&& sudo apt-get install -y code
```
Start VSCode by typing `code`, then press Ctrl+P and enter `ext install ajshort.ros` and press ENTER.
Reboot VM afterwards