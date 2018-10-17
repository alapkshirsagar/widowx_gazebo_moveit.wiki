Welcome to the widowx_gazebo_moveit wiki!

Here we provide instructions to run the gazebo simulation of WidowX Mark-II arm.

First, create a new catkin workspace and clone the github repository:

`mkdir -p ~/catkin_ws_widowx/src`

`cd ~/catkin_ws_widowx/src`

`git clone https://github.com/alapkshirsagar/widowx_gazebo_moveit.git`

`cd ~/catkin_ws_widowx`

`catkin_make`

`source devel/setup.bash`

The repository contains 

roslaunch widowx_gazebo widowx_arm_gazebo.launch



