Welcome to the widowx_gazebo_moveit wiki!

Here we provide instructions to run the Gazebo simulation of WidowX Mark-II arm and control it using MoveIt.
* Master branch of this repository works with ROS Melodic.
* For ROS Indigo and Kinetic use "indigo" branch.

Pre-requisites:
1. Install ROS-Indigo by following instructions from [here](http://wiki.ros.org/indigo/Installation/Ubuntu)
2. Install MoveIt by following instructions from [here](https://moveit.ros.org/install/) 
3. Install Arbotix controllers:
`sudo apt-get install ros-indigo-arbotix`
4. Install ROS Control by following instructions from [here](http://wiki.ros.org/ros_control#Install)
5. Install Gazebo ROS Control:
`sudo apt-get install ros-indigo-gazebo-ros-control`

First, create a new catkin workspace and clone the github repository:

`mkdir -p ~/catkin_ws_widowx/src`

`cd ~/catkin_ws_widowx/src`

`git clone https://github.com/alapkshirsagar/widowx_gazebo_moveit.git`

`cd ~/catkin_ws_widowx`

`catkin_make`

`source devel/setup.bash`

Copy _widowx_gazebo_moveit/widowx_gazebo/world/green_block/_ and _widowx_gazebo_moveit/widowx_gazebo/world/red_block_ to _/home/**your-username**/.gazebo/models/_  ('.gazebo' is a hidden folder. To view hidden folders in Ubuntu, use 'ctrl+H' or enable 'Show hidden files' from 'View' menu.)


We provide a launch file widowx_arm_gazebo.launch in the widowx_gazebo package to start all the required nodes. You can launch this file with this command:

`roslaunch widowx_gazebo widowx_arm_gazebo.launch`

You should see two windows pop-up, one with the WidowX Mark-II model in Gazebo and the other Rviz MoveIt plugin.



You can check MoveIt and Gazebo connection by planning a motion. To do this, move the arm using the interactive markers. Then go to 'Planning' tab in the Rviz plugin and select 'Plan and Execute'. This will generate a motion plan from robot's start pose to the end pose and the motion plan will be executed by the Gazebo model.
 
### Pick-place Action
widowx_block_manipulation package provides an action server (See widowx_block_manipulation/src/pick_and_place_action_server.cpp, widowx_block_manipulation/action/PickAndPlace.action and widowx_gazebo_moveit/widowx_block_manipulation/demo/block_manipulation_demo.cpp for details) for pick-and-place motion with the WidowX arm. 

To start the action server, run:
`rosrun widowx_block_manipulation pick_and_place_action_server`

This action server communicates with MoveIt and commands the arm in Gazebo. This action can be used by writing a ROS actionlib client (tutorial [here](http://wiki.ros.org/actionlib_tutorials/Tutorials/Writing%20a%20Simple%20Action%20Client%20%28Python%29))

## Getting block positions
Gazebo publishes the states of all the links on this topic `gazebo/link_states` 

## Frequently Encountered Errors

- Multiple Gazebo warnings: "Waited 1seconds for namespaces" followed by Gazebo error: "No namespace found"

Solution: Please refer to https://answers.ros.org/question/199401/problem-with-indigo-and-gazebo-22/ 
To update Ubuntu: run `sudo apt-get update` followed by `sudo apt-get upgrade`

- VMware: vmw_ioctl_command error Invalid argument.

Solution: Please refer to http://answers.gazebosim.org/question/13214/virtual-machine-not-launching-gazebo/

- c++ internal compiler error: Killed (program cc1plus)

Solution: Allocate 4GB RAM to your Ubuntu in virtual machine. 

- /opt/ros/kinetic/lib/libresource_retriever.so:_ undefined reference to `curl_easy_setopt@CURL_OPENSSL_3'
Solution: Add ``resource_retriever'' to find_package in CMakeLists.txt. Add ``resource_retriever'' to package.xml build and run dependencies.

