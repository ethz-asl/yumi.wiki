# YuMi ROS Integration in RobotStudio
If you run into any issues during or after following these instructions, please take a look at the __Troubleshooting__ section at the bottom of this Wiki for potential solutions.

## Before Setting Up Controller
**_Parallels Setup or be able to communicate_**  
**_Downloading this repo on Windows_**  
**_Definition of existing vs simulated YuMi_**  
**_Question: How to download RobotWare for grippers?_**

### _Using Existing System Backup File_
A backup of the YuMi system after following the steps detailed below has been included in this repo. This file allows you skip the steps below and begin controlling YuMi from ROS RViz. It is recommended to use the steps detailed below to setup the controller instead of using this file to ensure you understand how these files are added to the controller, and to ensure that these files integrate with YuMi correctly.

#### _Existing YuMi_
Below are details on how to setup the YuMi controller using the system backup folder located [here](https://github.com/ethz-asl/yumi/blob/master/yumi_support/system/backups/YuMi_Backup_Standard "YuMi System Backup").

1. Turn on YuMi and wait for the home screen to come up on the FlexPendant
2. Connect YuMi to your computer using an Ethernet cable from the XP23 Service Port
3. Open RobotStudio 6.0 or newer
4. Click Online, then click Add Controller
5. In the "Remote Controller" box, type: _192.168.125.1_
6. Click Add, controller should appear above
7. Click the controller, then click OK
8. Request Write Access from YuMi (more information below)
9. Click the Grant button in the popup window on the FlexPendant screen
10. Click the Backup drop down menu, then click Restore Backup... (more information below)
11. Click the "..." button on the right side of the window then Browse Files System...
12. Click the folder of the system backup file then click Select Folder (more information below)
13. Click OK and YuMi will restart its system with configurations from backup folder

__Part 8__ - _Controller Tab > Access Group > Request Write Access_  
__Part 10__ - _Controller Tab > Controller Tools > Backup Dropdown Menu > Restore Backup..._  
__Part 12__ - _\<path_to_yumi_repo\>/yumi_support/system/backups/YuMi_Backup_Standard_

Pull up Linux on a machine that is connected to YuMi by ethernet (mentioned in instruction #2 above) and ensure Linux is able to communicate with YuMi using the instructions given below in the __Check Communication with Controller from Linux__ section.

After checking that Linux is able to communicate with YuMi, skip to the __Moving YuMi from ROS__ section to setup YuMi to be ready to accept ROS trajectories.

**_Question: What if the user has different grippers?_**

#### _Simulated YuMi_
**_Need to get RS license to write up tutorial_**  
**_Question: Include system and station files for simulation?_**

## Setting Up the Controller
Below are instructions to setup the YuMi controller in RobotStudio to allow YuMi to be able to communicate with ROS. This works with both an existing YuMi and for simulation only purposes.

**_Note:_** _If you are planning to use a simulated YuMi instead of using the real robot, you must be able to communicate between the machine running RobotStudio and the machine running Linux._

#### _Existing YuMi_

1. Turn on YuMi and wait for the home screen to come up on the FlexPendant
2. Connect YuMi to your computer using an Ethernet cable from the XP23 Service Port
3. Open RobotStudio 6.0 or newer
4. Click Online, then click Add Controller
5. In the "Remote Controller" box, type: _192.168.125.1_
6. Click Add, controller should appear above
7. Click the controller, then click OK

You are now connected to the YuMi controller.

**_Question: Does the robot appear on the full license?_**  
**_Question: What about the grippers? Do they need to be added?_**

#### _Simulated YuMi_

1. Open RobotStudio 6.0 or newer
2. Create an empty station (more information below)
3. Add the YuMi robot using the ABB Robot Library (more information below)
  * Can also add gripper, instructions for that are below
4. Create controller from layout (more information below)
  * **_Need to get RS license to write up tutorial_**
  * **_Need to tell user to remember the system name. Suggest "YuMiROS"_**

__Part 2__ - _New > Empty Station > Create_  
__Part 3__ - _Home Tab > Build Station Group > ABB Library > Robots > IRB 14000_  
__Part 4__ - _Home Tab > Build Station Group > Robot System > From Layout..._

__Adding Grippers__
**_Question: Give this its own section to explain the different types of grippers?_** 

## Check Communication with Controller from Linux
This step does not need to be done, but is highly recommended to ensure that you are able to communicate with either the real or simulated controller of YuMi. 

Use the code below to check communication with YuMi from Linux. If you are able to communicate with the real or simulated controller for YuMi, continue on to the next section.

#### _Existing YuMi_
Open a terminal window in Linux, run the following command
```bash
ping 192.168.125.1
```
> This command sends some data packets to the device at the given IP address to see if it is able to get a response. 

The default IP address of YuMi robots are 192.168.125.1, which if the ethernet port is connected properly between YuMi and your desktop, the YuMi controller should send back some packets of information. If the terminal indicates that it is not able to find the host, please take a look at the troubleshooting section below for a possible solution.

#### _Simulated YuMi_
Open a terminal window in Linux, run the following command replacing \<robotstudio_ip\> with the IP address of the machine running RobotStudio
```bash
ping <robotstudio_ip>
```
> This command sends some data packets to the device at the given IP address to see if it is able to get a response.

If the terminal indicates that it is not able to find the host, please ensure that machine running RobotStudio is able to communicate with the machine running Linux. Also ensure that the correct IP address was used. To find the IP address of a Windows system, open up Command Prompt and run the code given below and the IP address will be listed as the IPv4 Address.
```bash
ipconfig
```
If this issue persists, please take a look at the troubleshooting section below for a possible solution.

## Transfer ROS Modules to Controller
Below are instructions on how to move the ROS modules in this YuMi repo to the robot controller. The ROS module files can be found [here](https://github.com/ethz-asl/yumi/tree/master/yumi_support/rapid "ROS Modules").

#### _Existing YuMi_
After connecting to the controller, do the following to copy the ROS module and system files onto the YuMi controller using RobotStudio.

1. Open up File Transfer (more information below)
  * The right side shows the files on YuMi, the left side shows the RobotStudio folder in Documents on your computer
2. On the YuMi files side (right side), create a folder called ROS and go into that folder (more information below)
3. On the PC Explorer side (left side), navigate to [ROS module files](https://github.com/ethz-asl/yumi/tree/master/yumi_support/rapid "ROS module files") in this repo
4. Highlight all of the ROS module and system files, then click the right arrow button in the middle

All the ROS module and system files should now be in a folder called ROS in the Home directory of the YuMi controller.

__Part 1__ - _Controller Tab > Controller Tools Group > File Transfer_  
__Part 2__ - _Right click > New Folder_

#### _Simulated YuMi_
Open up File Explorer, and go to the following directory replacing \*System Name\* with the name you gave your system above when setting up the controller:
```
Documents > RobotStudio > Systems > \*System Name\* > Home
```
> Replace \*System Name\* with the name you have the system in the previous section

Create a folder called "ROS" in the Home folder. Copy the files located here, and paste them into the newly created folder ROS.

## Add ROS Modules to Controller
Below are the instructions for adding the ROS modules in this YuMi repo to the robot controller's configuration. These steps are for both the real and the simulated controller for YuMi. 

**_Note:_** _If you are using an existing YuMi, you will need write access in order to do the steps below. To get write access, on the Controller Tab click Request Write Access. On the FlexPendant a window will appear saying that a user is requesting right access. Click the Grant button in the pop window on the FlexPendant screen and then you will be able to do the steps below._

1. Open up the Configuration Editor on the Controller tab (more information below)
2. Click "Task" on the left panel of the Configuration Editor Screen
3. Right click in the task window and choose "New Task..."
4. Add the first task in the **_Tasks_** table below, leave unnamed inputs blank
5. Click Ok and repeat until all tasks are finished
6. Click "Automatic Loading of Modules" from the left panel of the screen
7. Right click in the modules window and choose "New Automatic loading of modules..."
8. Add the first module in the **_Modules_** table below, leave unnamed input blank
9. Click Ok and repeat until all modules are finished
10. Ensure all tasks and modules have been inputted correctly
11. P-Start the controller to put changes into effect (more information below)

__Part 1__ - _Controller Tab > Configuration Group > Configuration Editor Dropdown > Controller_  
__Part 11__ - _Controller Tab > Controller Tools Group > Restart Dropdown > Reset RAPID (P-Start)_

**_Note:_** _If you are using an existing YuMi, the controller will reset and you will need to wait until the FlexPendant is back to the home screen_

#### _Tasks_
> Keep all unnamed inputs in the table above as the default value

|          Task          | Trust Level | Use Mechanical Unit Group |
|:----------------------:|:-----------:|:-------------------------:|
|  ROS_MotionServer_Left |   SysStop   |           rob_l           |
| ROS_MotionServer_Right |   SysStop   |           rob_r           |
|  ROS_StateServer_Left  |  No Safety  |           rob_l           |
|  ROS_StateServer_Right |  No Safety  |           rob_r           |

#### _Modules_
> Keep all unnamed inputs in the table above as the default value

|                 File                 |          Task          | All Tasks |
| ------------------------------------ |:----------------------:|:---------:|
| HOME:/ROS/ROS_motionServer.mod       |  ROS_MotionServer_Left |           |
| HOME:/ROS/ROS_motionServer_right.mod | ROS_MotionServer_Right |           |
| HOME:/ROS/ROS_stateServer.mod        |  ROS_StateServer_Left  |           |
| HOME:/ROS/ROS_stateServer_right.mod  |  ROS_StateServer_Right |           |
| HOME:/ROS/ROS_motion.mod             |          ROB_L         |           |
| HOME:/ROS/ROS_motion_right.mod       |          ROB_R         |           |
| HOME:/ROS/ROS_common.sys             |                        |    Yes    |
| HOME:/ROS/ROS_messages.sys           |                        |    Yes    |
| HOME:/ROS/ROS_socket.sys             |                        |    Yes    |

## Moving YuMi from ROS
All the relevant files have been added to YuMi using the instructions above. Below are instructions of how to set YuMi to be ready to accept ROS trajectory messages.

#### _Existing YuMi_
From this point on, a computer running RobotStudio is not needed to interface with YuMi. A computer running the RViz simulation of YuMi will need to be connected to YuMi to be able to control YuMi using ROS RViz. Instructions on how to run YuMi from ROS RViz can be found [here](https://github.com/ethz-asl/yumi/wiki "YuMi on ROS").

If an error appears on the FlexPendant, click the Acknowledge button on the bottom right of the screen. Common errors that may appear are detailed below in the **_Common Errors on the FlexPendant_** section.

1. On the FlexPendant, click the options menu on the top right and click Program Editor
2. Click on T_ROB_L in the Tasks and PRograms menu
3. Set the Program Pointer to Main in the Debug menu (more information below)
4. Click Tasks and Programs button on the top menu bar
5. Click on T_ROB_R, then click the Open button on the bottom right
6. Set the Program Pointer to Main in the Debug menu
7. Set YuMi in either manual (default) or automatic mode (description below)
8. Click the play button on the bottom right of the FlexPendant

__Part 3__ - _Debug (bottom menu bar) > PP to Main_  
__Part 7__ - _Quick Menu (bottom right button) > Operating Panel (top button) > Operating Mode > \*Preferred Mode\*_
> Preferred Mode can either be Manual or Automatic mode

**_Manual vs Automatic Mode_**  
By default, YuMi is set in Manual mode. In manual mode, the controller limits the max speed of arm movements to 250 millimeters per second (mm/s). Automatic mode allows YuMi to move up to 2 meters per second (m/s). Manual mode should be used for testing code to make sure the paths do not cause any collisions with external objects and to make sure that YuMi moves in the way you expect it to. After the code has been tested, Automatic mode can be used if higher speeds are required for the desired task.

**_Question: Does this actually change the speed for ROS or does it have a constant speed?_**

**_Common Errors on the FlexPendant_**  
Below is a common error that appears on the FlexPendant. This is a common issue with YuMi robots that may come up when turning on or retting the controller. This is normal, in most cases this error doesn't affect the robot. Be sure to acknowledge the message each time it appears.
```
Event Message 71367
No communication with I/O device

Description
During Start-up no communication was established ...
...
```

#### _Simulated YuMi_
If RobotStudio has been restarted, open the station that was used to set the configurations mentioned above. This can be done using _File > Open_.

1. Open up the Virtual FlexPendant (more information below)
  * If any errors come up, click the Acknowledge button on the bottom right
2. Open up the options menu by clicking the button on the top left and click Program Editor
3. Click on T_ROB_L in the Tasks and PRograms menu
4. Set the Program Pointer to Main in the Debug menu (more information below)
5. Click Tasks and Programs button on the top menu bar
6. Click on T_ROB_R, then click the Open button on the bottom right
7. Set the Program Pointer to Main in the Debug menu
8. Set YuMi in either manual (default) or automatic mode (description below)
9. Click the play button on the bottom right of the FlexPendant

**_Need to add turning motors on and enabling motors_**

__Part 1__ - _Controller Tab > Controller Tools Group > FlexPendant > Virtual FlexPendant_
__Part 3__ - _Debug (bottom menu bar) > PP to Main_  
__Part 8__ - _Quick Menu (bottom right button) > Operating Panel (top button) > Operating Mode > \*Preferred Mode\*_

**_Manual vs Automatic Mode_**  
By default, YuMi is set in Manual mode. In manual mode, the controller limits the max speed of arm movements to 250 millimeters per second (mm/s). Automatic mode allows YuMi to move up to 2 meters per second (m/s). Manual mode should be used for testing code to make sure the paths do not cause any collisions with external objects and to make sure that YuMi moves in the way you expect it to. After the code has been tested, Automatic mode can be used if higher speeds are required for the desired task.

## Moving Forward
After the steps above have been completed and YuMi has been reset using P-Start, then YuMi has all the files and configurations to receive ROS trajectories. An existing robot will retain these configurations even after being turned off and back on. 

If the robot is turned of and turned back on (or RobotStudio is restarted for the simulated robot), repeat the instructions in the __Moving YuMi from ROS__ section to set YuMi to be ready to receive ROS trajectories.

### _Saving the Station for Future Use_
Below are instructions on how to save the current configuration for future use.

#### _Existing YuMi_
Whenever major changes are going to be done to the YuMi system (adding/deleting large amounts of code, changing system configurations, etc), be sure to create a system backup before going ahead and making the modifications. It is advised to create a system backup after setting up the controller using the instructions above. Instructions for creating and restoring from system backups is shown below.

**_Creating a System Backup_**

1. Request Write Access from YuMi (more information below)
2. Click the Grant button in the popup window on the FlexPendant screen
3. Click the Backup drop down menu, then click Create Backup... (more information below)
4. **_Optional_** Change the name of the backup file and ensure the file is in the desired directory
5. Click OK and the system backup will be created

__Part 1__ - _Controller Tab > Access Group > Request Write Access_  
__Part 3__ - _Controller Tab > Controller Tools > Backup Dropdown Menu > Create Backup..._

**_Restoring from a System Backup_**

1. Request Write Access from YuMi (more information below)
2. Click the Grant button in the popup window on the FlexPendant screen
3. Click the Backup drop down menu, then click Restore Backup... (more information below)
4. Click the "..." button on the right side of the window then Browse Files System...
5. Click the folder of the system backup file then click Select Folder
6. Click OK and YuMi will restart its system with configurations from backup folder

__Part 1__ - _Controller Tab > Access Group > Request Write Access_  
__Part 3__ - _Controller Tab > Controller Tools > Backup Dropdown Menu > Restore Backup..._

#### _Simulated YuMi_
**_Need to get RS license to write up tutorial_**

## Troubleshooting

#### _YuMi Does Not Show Up in the ABB Library_
YuMi is only available on RobotStudio 6.0 or newer. In order to install this version of RobotStudio, you must have Windows 8.1 or newer installed in your machine.

#### _Error Communicating with YuMi from either Linux or Windows_
Solutions given in this section may also work with Parallels on Windows and/or other virtual machine softwares, but these steps have only been tested with Parallels Mac.

**_Add Parallels Networking stuff_**

#### _I Am Not Able to Load a Previously Made Station for My Simulated YuMi_
After setting up the YuMi robot as detailed above, saving the station, and closing the program, there have been some issues reopening a previously saved station. If this occurs on the station that you used to setup with simulated YuMi with ROS, you will need to redo the steps above in order to setup a new simulated YuMi.

#### _Does RobotStudio Exist for Other Operating Systems?_
Currently, ABB has only developed RobotStudio for Windows.