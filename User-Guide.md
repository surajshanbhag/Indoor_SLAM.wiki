This page will provide steps on using this git repository and running INDOOR_SLAM for the robot described in the Hardware section.

This page is a User guide to run all the software.

**NOTE**: use `chmod +x <script> `to update execute permissions for each script before executing the scripts mentioned

# **Setting up:**

1.Follow the instructions and setup your RP3 and Laptop.

2.First connect The Left side camera to the RPI3

3.Wait for 20s for it to initialize

4.Next, connect The Right side camera to the RPI3

5.Wait for 20s for it to initialize

6.The Laptop IP is assumed to be `10.42.0.1`. In case the IP is different change the IP (10.42.0.1) in the following files to the IP of your PC

-     Indoor_SLAM/src/auto_scripts/pi/scripts/start_left.sh
-     Indoor_SLAM/src/auto_scripts/pi/scripts/start_right.sh
-     Indoor_SLAM/src/auto_scripts/pi/scripts/start_motor.sh
-     Indoor_SLAM/src/auto_scripts/pi/scripts/start_encoder.sh

7.Navigate to Indoor_SLAM/src/auto_scripts/pi folder and execute run_stereo_streamer.sh.

8.The left Camera should turn on first and 20s later the right camera should turn on.

9.On the laptop navigate toIndoor_SLAM/src/auto_scripts/pc/ folder and execute run_receiver.sh

10.On a new command line start` rqt` by typing 
-     rqt

11.Add 2 image_view plug-ins to view the camera feed. Find it in Plugins Menu -> Visualization -> Image View

12.Select `/camera/left/image_raw` on one and `/camera/right/image_raw` on the other `image_view` dialogue box. The feed should now be visible and should be similar to the screenshot shown below.

13.To shut down all processes use the below command on both pi and laptop
-     $ pkill screen  

# **Motor Encoder Setup**

1.Follow the instructions and setup the hardware and turn on the power to encoders and motor

2.On the PI navigate to `Indoor_SLAM/src/auto_scripts/pi` folder and execute `run_motor.sh`

3.On the PC connect the Microsoft XBOX 360 controller

4.On the PC navigate to Indoor_SLAM/src/auto_scripts/pc folder and execute run_motor.sh

5.Use the joy stick to navigate. ( try pressing A if joystick does not respond)

6.Move to RVIZ window

7.In the RVIZ GUI choose the fixed frame as 'odom'

8.Add a display of type 'Robot Model'. the model of the robot matching the model we created should appear in the window. To know more about this please check hardware description.

9.When the robot moves in the real world, the robot model in the RVIZ should move by approximately the same amount. This is the base localization used for mapping.

10.Please ensure that the Camera setup and Motor setup were successful before proceeding.

## **Running ORBSLAM**


Please Check the ORBSLAM2 ROS setup before proceeding

1.On the PI Navigate to `Indoor_SLAM/src/auto_scripts/pi `folder and execute `run.sh` (starts both motors and streamer)

2.On the PC Navigate to `Indoor_SLAM/src/auto_scripts/pc` folder and execute `run_base.sh`

3.navigate to ORBSLAM2 directory

3.execute 
-     rosrun ORB_SLAM2 Stereo Vocabulary/ORBvoc.txt Examples/Stereo/EuRoC.yaml true


This executes ORBSLAM to the default settings including the rectification parameters. The calibration details are available in `left.yaml `and `right.yaml`


### **Running RTAB**

1.On the PI Navigate to `Indoor_SLAM/src/auto_scripts/pi `folder and execute` run.sh `(starts both motors and streamer)

2.On the PC Navigate to `Indoor_SLAM/src/auto_scripts/pc` folder and execute `run.sh`