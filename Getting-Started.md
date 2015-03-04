Welcome! The team is designing the software on top of ROS (on Ubuntu) and using git for version control. Here are some steps to get started.<br>
1. Get access to a Ubuntu system. If you haven't already got this options include dual booting [needs link] or using a virtual box [https://www.virtualbox.org/wiki/Downloads <-- this is the easier option].<br>
2. Download and install ROS [http://wiki.ros.org/hydro/Installation/Ubuntu] or [http://wiki.ros.org/indigo/Installation/Ubuntu] depending on your version of Ubuntu. Make sure you install the FULL version. <br>
3. Follow the beginner ROS tutorial [http://wiki.ros.org/ROS/Tutorials]. <br>
4. Brush up on c++ [http://www.cplusplus.com/doc/tutorial/]. <br>
5. Create a github account and ask to be added to the repo. <br>
6. Pull down this git repo (git clone https://github.com/bluesat/owr_software.git). <br>

If you would like to take a look at our GUI software:<br>
7. Run (sudo apt-get install synaptic) to install synaptic, a package manager, if you don't have it installed yet.<br>
8. Run synaptic (sudo synaptic) and input your password.<br>
9. Using synaptic, search and install the packages named "freeglut", "libprotoc-dev", "protobuf-c-compiler", "protobuf-compiler", "python-protobuf".<br>
10. Change to the current branch (git checkout origin/widgetGui)<br>
11. Change directory to owr_software/gui/.<br>
12. Run (catkin_make) to compile all the code. Note: there may be dependency errors which may prevent compilation from succeeding. If this is the case, please add the problem to the issue tracker.<br>
13. Run (source devel/setup.bash) to setup the shell environment (this has to be done for every new shell if you want to run the apps).<br>
14. Open another terminal or terminal tab and run (roscore). This allows ROS apps to start communicating.<br>
15. Run (rosrun owr_gui glutgui) to start the app used for guiding the rover, or run (rosrun owr_gui analysis) to start the app used for scientific analysis of a location.

A helpful (visual!) slideshow about what ROS actually is: 
http://courses.cs.washington.edu/courses/cse466/11au/calendar/ros_cc_1_intro-jrsedit.pdf

## Help, I'm new to coding
* I've never written a line of code but I'm interested: Try http://learn.code.org or http://www.codecademy.com/tracks/python. They are for kids so it's a gentle and slightly silly intro to coding
* I know a little code but nothing like c / c++: http://www.cprogramming.com/tutorial/lesson1.html

## Help, I don't know how to use git
* A nice tutorial: http://try.github.io/levels/1/challenges/1
* A technical explanation http://www.sbf5.com/~cduan/technical/git/
* A visual guide to what git commands actually do! http://marklodato.github.io/visual-git-guide/index-en.html