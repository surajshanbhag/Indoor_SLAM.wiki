This page will provide the steps to setup the Raspberry Pi and the PC for implementing Indoor SLAM.

Setting up Raspberry Pi 3:

Follow the steps below to setup the Pi with Raspbian OS 

1. Install Raspbian OS - RASPBIAN JESSIE LITE, Kernel version: 4.4  on an SD Card that has at least 32 Gb of memory from https://www.raspberrypi.org/downloads/raspbian/

2. Insert the SD card with the image onto the Raspberry Pi.

3. Connect the Raspberry Pi to the Internet.

4. Open Terminal

5. Run the following commands in the terminal one after the other: 
1.       sudo apt-get update

2.       sudo apt-get upgrade

3.       sudo raspi-config

Follow the on-screen instructions and select the commands to finish the Raspberry Pi setup

6. Press 1: To Change the password

7. Press 5: Interface Options

10.   Press P2: Enable SSH

11.   Press 5: Interface Options

12.   Press P5: Enable I2C

13.   Press 4: Localization Options

14.   Press I2: Change Time Zone

15.   Select: US, Eastern

16.   Press 7: Advances Options

17.   Press A1: Expand Filesystem

18.   Select Yes

19.   Select Finish

20.   Yes to reboot

Install ROS Kinetic:
1.       Open Terminal:

2.       Type: sudo dd if=/dev/zero of=/swap.file bs=1M count=1024

3.       Confirm file is created by typing: ls /

4.       You should see swap.file

5.       Type: sudo chmod 600 /swap.file

6.       Type: sudo mkswap /swap.file

7.       Type: sudo swapon /swap.file

8.       Type: free –h

9.       Confirm that swap.file appears as 1.1Gb

10.   Open Internet browser

11.   Goto: http://wiki.ros.org/ROSberryPi

12.   Click on install ROS kinetic

13.   Follow the instructions 