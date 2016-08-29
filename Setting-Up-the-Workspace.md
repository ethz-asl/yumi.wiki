# Setting Up the Workspace
The purpose of the [workspace setup file](https://github.com/ethz-asl/yumi/blob/master/setup_ws/setupWS.bash "Workspace Setup File") is to allow for the all the dependencies of this repo to be added automatically to a folder in the home directory in folder called _yumi\_ws_. This page describes how to use this setup file along with some basic understanding an functionality of YuMi in ROS.

#### _Sections_

[Initialize and Setup Workspace](https://github.com/ethz-asl/yumi/wiki#initialize--setup-workspace "Initialize and Setup Workspace")

[Running YuMi in RViz](https://github.com/ethz-asl/yumi/wiki#running-yumi-in-rviz "Running YuMi in RViz")

[Functionality of YuMi in RViz](https://github.com/ethz-asl/yumi/wiki#functionality-of-yumi-in-rviz "Functionality of YuMi in RViz")

[Updating to a Newer Version](https://github.com/ethz-asl/yumi/wiki#updating-to-newer-version "Updating to a Newer Version")

[Questions?](https://github.com/ethz-asl/yumi/wiki#questions "Questions?")

## Initialize & Setup Workspace
A bash file has been made in order to full initialize and setup the YuMi ROS workspace. Please be familiar with the contents of this file before setting up the workspace

#### _Run Workspace Setup Script_
In order to setup the workspace, run the following commands:
```bash
cd ~
git clone https://www.github.com/ethz-asl/yumi
bash yumi/setup_ws/setupWS.bash
```
> The commands above ensure that you are in the home directory, get the YuMi repo from GitHub, and run the setup bash script

#### _Explanation of Workspace Setup Script_
The [setup file](https://github.com/ethz-asl/yumi/blob/master/setup_ws/setupWS.bash "YuMi Workspace Setup File") shown above will do the following sets of operations:

1. Check if the folder "yumi_ws" already exists in the home directory
2. Notify the user to read this Wiki first before continuing and ask the user if they would like to continue
3. Ask the user if ROS Indigo is already installed. If not, it will go ahead and install it
4. Ensure that ROS Indigio MoveIt! has been installed
5. Create a directory called "yumi_ws" and move/add all the necessary repositories to run the YuMi files
6. Build the workspace using catkin
7. Ask the user if they would like to add various commands to the bashrc file for easier use of the repo **_(Recommended!)_**
8. Notify the user if the setup of the workspace has finished successfully and advise to source the bashrc file

[Back to top](https://github.com/ethz-asl/yumi/wiki#welcome-to-the-yumi-wiki "Back to Top")

## Running YuMi in RVIZ
> Depending on whether you allowed the setup to add quick commands, running YuMi on the real or fake controller will have different commands. Both commands are listed below to run the different YuMi files, but installing the quick commands is highly recommended due to ease of use.

To run YuMi in either demo mode or on the real controller, ensure that roscore is running in the background. To run roscore, run the following command in a seperate terminal:
```bash
roscore
```
> The command above runs the ROS core service.

#### _Running YuMi Simulation as a Demo (not on the real robot)_
Use the following commands to run YuMi in demo mode with two grippers and displaying YuMi in RViz

Using YuMi quick commands, run:
```bash
yumi_demo rviz two_grippers
```
> For more information on YuMi quick commands, please take a look at the [YuMi Quick Commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page")

Without YuMi quick commands, run:
```bash
roslaunch yumi_moveit_config demo.launch rviz:=true two_grippers:=true
```
> The commands above run  a simulated YuMi with two grippers and displaying YuMi in RViz.

#### _Running YuMi Simulation with Real Controller (existing YuMi)_
> YuMi needs to be configured to accept ROS messages in order to be able to control YuMi from RViz (ROS). The instructions for setting up YuMi to accept ROS messages from RobotStudio (ABB software) can be found [here](https://github.com/ethz-asl/yumi/wiki/YuMi-ROS-Integration "YuMi ROS Integration").

To run YuMi on the real controller, use the following commands but replace <robot_ip> with the IP address of your YuMi robot:
> The default YuMi IP address is 192.168.125.1

Using YuMi quick commands, run the following commands in separate terminals:
```bash
yumi_server
yumi rviz two_grippers
```
> For more information on YuMi quick commands, please take a look at the [YuMi Quick Commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page")

Without YuMi quick commands, run the following commands in separate terminals:
```bash
roslaunch yumi_support robot_interface.launch
roslaunch yumi_moveit_config moveit_planning_execution.launch rviz:=true two_grippers:=true
```
> The commands above run the server that communicates the joint trajectories to the real controller at the default IP address (mentioned above), and runs communicates with an existing YuMi with two grippers, displaying its current state in RViz

[Back to top](https://github.com/ethz-asl/yumi/wiki#welcome-to-the-yumi-wiki "Back to Top")

## Functionality of YuMi in RViz
> Last Updated: August 8th, 2016

#### _Planning Groups_
YuMi can manipulated in RViz using its left arm, right arm, or both arms (simultaneous motion). Functionality for the grippers is currently being developed and will be added to RViz once they are finished. To change the current planning group, click the planning group drop down arrow (location below) and choose the desired planning group. 
> Motion Planning > Planning Request > Planning Group

#### _Group States_
The group states of the "Calc", "Home", and "Ready" poses that ABB provides with YuMi and the YuMi Windows 10 app have been put into the RViz simulation. To move the robot to either of these positions, set the goal position to the desired pose (location below), click update, and click "Plan and Execute". This will move the robot to the desired group state pose. Poses can be added by inputting new group states in the [YuMi SRDF file](https://github.com/ethz-asl/yumi/blob/master/yumi_moveit_config/config/yumi.srdf "YuMi SRDF file"). Please refer to the [ROS SRDF page](http://wiki.ros.org/srdf "ROS URDF Page") for any questions regarding how to modify the SRDF file.
> Planning Tab > Select Goal State > click the drop down menu

#### _Workspace_
The workspace around YuMi (table and support) is the current setup of YuMi at ETH Zurich. The workspace elements can be removed or modified from the [YuMi URDF file](https://github.com/ethz-asl/yumi/blob/master/yumi_description/urdf/yumi.urdf "YuMi URDF file"). Please refer to the [ROS URDF page](http://wiki.ros.org/urdf "ROS URDF Page") for any questions regarding how to modify the URDF file.

#### _Resources_
To understand how to use RViz and do path planning with a manipulator, please refer to the [ROS Tutorial](http://wiki.ros.org/rviz/Tutorials "RViz ROS Tutorial")

[Back to top](https://github.com/ethz-asl/yumi/wiki#welcome-to-the-yumi-wiki "Back to Top")

## Updating to Newer Version
In order to update the YuMi files to newly updated code from this repo, use the following commands in a terminal window:
```bash
cd ~/yumi_ws/src/yumi
git checkout master
git pull origin master
```
> The commands above change the current directory to the YuMi directory, ensure that the user is on the master branch, and gets the latest code from the master branch from the YuMi repo.

You do not need to update the YuMi quick commands when updating any code in this repo (unless the user deleted code after pulling or cloning). If you have multiple remotes for this repo, please ensure that *origin* is the repo from the "ethz-asl" remote or adjust the command accordingly.

[Back to top](https://github.com/ethz-asl/yumi/wiki#welcome-to-the-yumi-wiki "Back to Top")

## Questions?
If you have any questions, please feel free to contact: 

Frederick Wachter - wachterfreddy@gmail.com

[Back to top](https://github.com/ethz-asl/yumi/wiki#welcome-to-the-yumi-wiki "Back to Top")