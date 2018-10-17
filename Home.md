Welcome to the widowx_gazebo_moveit wiki!

Here we provide instructions to run the Gazebo simulation of WidowX Mark-II arm.

First, create a new catkin workspace and clone the github repository:

`mkdir -p ~/catkin_ws_widowx/src`

`cd ~/catkin_ws_widowx/src`

`git clone https://github.com/alapkshirsagar/widowx_gazebo_moveit.git`

`cd ~/catkin_ws_widowx`

`catkin_make`

`source devel/setup.bash`

We provide a launch file widowx_arm_gazebo.launch in the widowx_gazebo package to start all the required nodes. You can launch this file with this command:

`roslaunch widowx_gazebo widowx_arm_gazebo.launch`

You should see two windows pop-up, one with the WidowX Mark-II model in Gazebo and the other Rviz MoveIt plugin.



You can check MoveIt and Gazebo connection by planning a motion. To do this, move the arm using the interactive markers. Then go to 'Planning' tab in the Rviz plugin and select 'Plan and Execute'. This will generate a motion plan from robot's start pose to the end pose and the motion plan will be executed by the Gazebo model.
 
### Pick-place Action
widowx_block_manipulation package provides an action server (See widowx_block_manipulation/src/pick_and_place_action_server.cpp) for pick-and-place motion with the WidowX arm. This action server communicates with MoveIt and commands the arm in Gazebo. This action can be used by writing a ROS actionlib client (tutorial: http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient)

