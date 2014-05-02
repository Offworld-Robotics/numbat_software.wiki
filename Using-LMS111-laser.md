On x86: <br>
$ sudo apt-get install ros-hydro-lms1xx<br>
$ rosrun lms1xx LMS1xx_node _host:=192.168.3.7<br>

On sabre lite:<br>
$ mkdir -p lidar/src<br>
$ cd lidar/src<br>
$ git clone https://github.com/clearpathrobotics/LMS1xx<br>
$ cd ..<br>
$ catkin_make<br>
$ catkin_make install<br>
$ source install/setup.sh<br>
Then you can run the node (use rviz to see data):<br>
$ rosrun lms1xx LMS1xx_node _host:=192.168.3.7<br>
$ rosrun rviz rviz (the tf frame is /laser)<br>