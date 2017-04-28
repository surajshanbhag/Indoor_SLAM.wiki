This page will provide the steps to setup the Raspberry Pi and the PC for implementing Indoor SLAM.

**Setting up Raspberry Pi 3:**

Follow the steps below to setup the Pi with Raspbian OS 

1. Install Raspbian OS - RASPBIAN JESSIE LITE, Kernel version: 4.4  on an SD Card that has at least 32 Gb of memory from https://www.raspberrypi.org/downloads/raspbian/

2. Insert the SD card with the image onto the Raspberry Pi.

3. Connect the Raspberry Pi to the Internet.

4. Open Terminal

5. Run the following commands in the terminal one after the other: 
1.     sudo apt-get update

2.     sudo apt-get upgrade

3.     sudo apt-get install screen

4.     sudo raspi-config

Follow the on-screen instructions and select the commands to finish the Raspberry Pi setup

6. Press 1: Change the password

7. Press 5: Interface Options

8. Press P2: Enable SSH

9. Press 5: Interface Options

10. Press P5: Enable I2C

11. Press 4: Localization Options

12. Press I2: Change Time Zone

13. Select: Appropriate Time zone

14. Press 7: Advanced Options

15. Press A1: Expand Filesystem

16. Select Yes when prompted

17. Select Finish

18. Select Yes to reboot

**Installing ROS Kinetic on Raspberry Pi with Raspbian:**

1. Open Terminal and type:
1.     sudo dd if=/dev/zero of=/swap.file bs=1M count=1024

2. Confirm if the file is created by typing: 
1.     ls /

3. You should see a swap.file

4. Type the following commands in the terminal: 

1.     sudo chmod 600 /swap.file
2.     sudo mkswap /swap.file
3.     sudo swapon /swap.file
4.     free –h

5. Confirm that swap.file appears as 1.1Gb

6. Open Internet browser

7. Goto: http://wiki.ros.org/ROSberryPi

8. Click on install ROS kinetic

9. Follow the instructions provided in the link.

**Setting up PC**

Installing Screen:
1. Run the following command in the terminal to install screen on Ubuntu
1.     sudo apt-get install screen

Installing ROS:

1. Go to http://wiki.ros.org/kinetic/Installation/Ubuntu 
and follow the instructions given to install ROS Kinetic and follow the tutorials to setup a catkin workspace and other essentials.


Installing ORB-SLAM2:

1. Go to https://github.com/raulmur/ORB_SLAM2
, the git repository and follow the instructions for installing ORB_SLAM2.

Installing RTABMAP:

1. Go to https://github.com/introlab/rtabmap_ros#rtabmap_ros
and follow the commands to install RTABMAP on ROS Kinetic.

2. The link http://wiki.ros.org/rtabmap_ros
contains all extensive documentation and few demos to get familiar with RTABMAP.


**Starting INDOOR_SLAM**

1. Clone the INDOOR_SLAM git repository into the source folder of catkin workspace. For example:

1.     cd ~/catkin_ws/src
2.     git clone https://github.com/surajshanbhag/Indoor_SLAM.git

2. Source the catkin workspace by 

1.     cd ..
2.     source catkin_ws

3. Source catkin devel folder

1.     source ~/catkin_ws/devel/setup.bash




