# Setting Up the Workspace
The purpose of the [workspace setup file](https://github.com/ethz-asl/yumi/blob/master/setup_ws/setupWS.bash "Workspace Setup File") is to allow for the all the dependencies of this repo to be added automatically to a folder in the home directory in folder called _yumi\_ws_. This page describes how to use this setup file along with some basic understanding an functionality of YuMi in ROS.

#### _Sections_

* [Before Setting Up the Workspace](https://github.com/ethz-asl/yumi/wiki/Setting-Up-the-Workspace#before-setting-up-the-workspace "Before Setting Up the Workspace")
* [Initialize and Setup Workspace](https://github.com/ethz-asl/yumi/wiki/Setting-Up-the-Workspace#initialize-and-setup-workspace "Initialize and Setup Workspace")
* [Running YuMi with ROS](https://github.com/ethz-asl/yumi/wiki/Setting-Up-the-Workspace#running-yumi-with-ros "Running YuMi with ROS")

## Before Setting Up the Workspace
Before setting up the workspace, the [Leap Motion SDK](https://developer.leapmotion.com/v2 "Leap Motion SDK") needs to be downloaded and extracted. The extracted folder should be called _LeapDeveloperKit\_2.3.1+31549\_linux_. Open this folder, and find the subfolder called _LeapSDK_. Copy this folder to your home directory. Once the _LeapSDK_ folder is in the home directory, then follow the steps in the next section to setup the YuMi ROS workspace.

**_NOTE:_** If the _LeapSDK_ folder is not in your home directory before continuing, then the steps shown below will not work properly and may cause issues with building the YuMi ROS workspace and/or lose functionality in the repo. Also, do not change the name of this folder since the workspace setup file requires the original name.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-the-Workspace#setting-up-the-workspace "Back to Top")

## Initialize and Setup Workspace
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

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-the-Workspace#setting-up-the-workspace "Back to Top")

## Running YuMi with ROS

The following list of wiki pages goes through the steps of how to setup YuMi to be able to interface with ROS. The steps from these wiki pages should be done in the order shown below.

1. [Setting up YuMi in RobotStudio](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi-in-RobotStudio "Setting up YuMi in RobotStudio")
2. [Setting up YuMi](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi "Setting up YuMi")
3. [Setting up ROS](https://github.com/ethz-asl/yumi/wiki/Setting-Up-ROS "Setting up ROS")

If the user would like to only run a simulated YuMi and not interface with an existing one, please refer to the section on how to do so on the [Setting up ROS wiki page](https://github.com/ethz-asl/yumi/wiki/Setting-Up-ROS#working-with-only-a-simulated-yumi "Setting up ROS Wiki Page").

For more information on YuMi Quick Commands, please refer to the [YuMi Quick Commands wiki page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Wiki Page").

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-the-Workspace#setting-up-the-workspace "Back to Top")