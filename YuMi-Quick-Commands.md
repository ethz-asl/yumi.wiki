# YuMi Quick Commands Description

The purpose of the YuMi quick commands is to make it easier to execute the neccessary files to bring YuMi into ROS either strictly in simulation or through communication with the controller of an existing YuMi. 

#### _YuMi Quick Commands Simple Description_

The YuMi quick commands consist of three command line inputs: yumi_demo, yumi, and yumi_server. The **yumi_demo** command brings a strictly simulated YuMi into ROS. The **yumi** and **yumi_server** commands both are used for interfacing with an existing YuMi. These files load the YuMi model into ROS and communicate with the controller to send motion commands and receive the robot state respectively. As described below, the operations performed by **yumi** and **yumi_server** can all be done just through the **yumi** command with the correct additional parameters, but this is not suggested since a more straight forward approach is to first ensure that the motion and state servers on ROS are communicating with the existing YuMi before loading YuMi into ROS.

#### _List of YuMi Quick Commands_

Below is a list of the YuMi quick commands along with a short description. All of these commands have additional parameters that added to perform different operations like loading two grippers when loading YuMi into ROS.

|   Command   |                                  Description                                  |
|:-----------:|:-----------------------------------------------------------------------------:|
|  yumi_demo  |                         Load a simulated YuMi into ROS                        |
|     yumi    |       Load a real YuMi into ROS using feedback from the YuMi controller       |
| yumi_server | Run the motion and state servers used to communicate with the YuMi controller |

Below shows the command line equivalents of running the YuMi quick commands. Please not that the additional parameters shown in the next section cannot be used the same way as they are used when executing with YuMi quick commands. For more information, please look at the **_List of Additional Parameters for YuMi Quick Commands_** section.

```bash
yumi_demo
rosrun yumi_moveit_config demo.launch
```

```bash
yumi
rosrun yumi_moveit_config moveit_planning_execution.launch
```

```bash
yumi_server
rosrun yumi_support robot_interface.launch
```

#### _List of Additional Parameters for YuMi Quick Commands_

**Simulated YuMi**

By default, running the **yumi_demo** command by default will load YuMi into ROS without loading YuMi into RViz (visualizer) and YuMi will be loaded into ROS with a VI sensor attached to the left arm and a gripper attached to the right arm. Two additional parameters, **rviz** and **two_grippers** can be executed along with **yumi_demo** to load YuMi into RViz and to put grippers on each arm of YuMi when loading YuMi into ROS.

|   Parameter  |                                 Description                                |
|:------------:|:--------------------------------------------------------------------------:|
|     rviz     | Load RViz at execution in order to show the simulated YuMi in a simulation |
| two_grippers |           Load YuMi into ROS with a gripper attached to each arm           |

If the user would like to run a simulated YuMi with default parameters as described above:

```bash
yumi_demo
```

If the user would like to also load YuMi into RViz

```bash

**yumi**
* rviz
* two_grippers
* robot_interface
* state_servers_only
* IP Address

**yumi_server**
* state_servers_only
* two_grippers
* IP Address