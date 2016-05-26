# YuMi ROS Integration in RobotStudio

## Setting Up the Controller
Below are instructions to setup the robot controller in RobotStudio for both an existing YuMi and for simulation only purposes.

**_Note:_** _If you are planning to use a simulated YuMi instead of using the real robot, you must be able to communicate between the machine running RobotStudio and the machine running Linux._

#### _Existing YuMi_

1. Turn on YuMi and wait for the home screen to come up on the FlexPendant
2. Connect YuMi to your computer using an Ethernet cable from the XP23 Service Port
3. Open RobotStudio 6.0 or newer
4. Create an empty station (more information below)
5. Connect to the YuMi controller from the Controller tab (more information below)
  1. In the "Remote Controller" box, type: _192.168.125.1_
  2. Click Add, controller should appear above
  3. More Instructions... __!!!!!!__

__Part 4__ - _New > Empty Station > Create_  
__Part 5__ - _Controller Tab > Access Group > Add Controller Dropdown > Add Controller..._

**_NOTE: What about the grippers? Do they need to be added?_**

#### _Simulated YuMi_

1. Open RobotStudio 6.0 or newer
2. Create an empty station (more information below)
3. Add the YuMi robot using the ABB Robot Library (more information below)
  * Can also add gripper, instructions for that are below
4. Create controller from layout (more information below)

__Part 2__ - _New > Empty Station > Create_  
__Part 3__ - _Something_  
__Part 4__ - _Something_

__Adding Grippers__
**_Give this its own section to explain the different types of grippers?_**

## Check Communication with Controller from Linux
Use the code below to check communication with YuMi from Linux. If you are able to communicate with the real or simulated controller for YuMi, continue on to the next section.

#### _Existing YuMi_
Open a terminal window in Linux, run the following command
```bash
ping 192.168.125.1
```
> This command sends some data packets to the device at the given IP address to see if it is able to get a response. 

The default IP address of YuMi robots are 192.168.125.1, which if the ethernet port is connected properly to YuMi and your desktop, should send back some packets of information. If the terminal indicates that it is not able to find the host, please take a look at the troubleshooting section below for a possible solution.

#### _Simulated YuMi YuMi_
Open a terminal window in Linux, run the following command replacing \<robotstudio_ip\> with the IP address of the machine running RobotStudio
```bash
ping <robotstudio_ip>
```
> This command sends some data packets to the device at the given IP address to see if it is able to get a response.

If the terminal indicates that it is not able to find the host, please ensure that machine running RobotStudio is able to communicate with the machine running Linux. Also take a look at the troubleshooting section below for a possible solution.

## Transfer ROS Modules to Controller

**_Real Controller needs to grant writing rights_**

## Add ROS Modules to Controller
Below are the instructions for adding the ROS modules in the YuMi repo to the robot controller. These steps are for both the real and the simulated controller for YuMi. The ROS module files can be found [here](https://github.com/ethz-asl/yumi/tree/master/yumi_support/rapid "ROS Modules").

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

|                     File                    |          Task          | All Tasks |
| ------------------------------------------- |:----------------------:|:---------:|
| HOME:/ROS/TwoArm/ROS_motionServer.mod       |  ROS_MotionServer_Left |           |
| HOME:/ROS/TwoArm/ROS_motionServer_right.mod | ROS_MotionServer_Right |           |
| HOME:/ROS/TwoArm/ROS_stateServer.mod        |  ROS_StateServer_Left  |           |
| HOME:/ROS/TwoArm/ROS_stateServer_right.mod  |  ROS_StateServer_Right |           |
| HOME:/ROS/TwoArm/ROS_motion.mod             |          ROB_L         |           |
| HOME:/ROS/TwoArm/ROS_motion_right.mod       |          ROB_R         |           |
| HOME:/ROS/TwoArm/ROS_common.sys             |                        |    Yes    |
| HOME:/ROS/TwoArm/ROS_messages.sys           |                        |    Yes    |
| HOME:/ROS/TwoArm/ROS_socket.sys             |                        |    Yes    |


## Troubleshooting

- If you are using a virtual machine (VM), ensure that you VM can communicate with your ethernet port on your host PC
- To work with YuMi, RobotStudio 6.0 or newer is required. This version of RobotStudio can only run on Windows 8.1 or newer.
- May need to restart process if controller isn't loading. If issue persists, look online for solutions or contact ABB.