This is a guide to what needs to be run to start the robot.
*Still a Work in Progress*
# 1. ROS
The first thing that needs doing is you need to start roscore on one of the networked computers (probably a sabre as they have Ethernet connection to the router). On the other computers you need to setup them up to connect to the machine running roscore. You will need to do this in every terminal window running a ros process (TODO: explain how to do this)

# 2. GPS
This should be run on whichever computer is handling gps, the different rosrun programs can be run on different devices if needed
1. In a terminal window change to the gps directory. 
2. run "catkin_make" and then "source devel/setup.bash" 
3. run roslaunch agvc_gps agvc_gps_tcp.launch and leave it open. It will display errors until the gps has a full satelite lock so just ignore them (could take a few minutes to get a full lock). **The GPS reciver must have the ip address 192.168.3.18. [Which is its current static IP address. To change GPS settings go to http://192.168.3.18]** If you need to change this edit line 92 in tcp_nmea_gps_driver.py in gps/src/agvc_gps/src.
4. To start gps logging, repeate steps 1 and 2 and then run owr_gps_logging gpsLogger. This logs to the folder it was run in, in the kml file format which can be viewed in google earth.
TODO: add instructions for gui

# 3. Vision
TODO

# 4. Lidar
TODO

# 6. Control 
Has this been done for the new robot yet???! 
4. Le
