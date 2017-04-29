This page will provide steps on using this git repository and running INDOOR_SLAM for the robot described in the Hardware section.

This page is a User guide to run all the software.

**NOTE**: use `chmod +x <script> `to update execute permissions for each script before executing the scripts mentioned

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
![](file:///C:/Users/abhis/Downloads/Indoor_SLAM-master/Indoor_SLAM-master/doc/Images/stereo_view.png)
