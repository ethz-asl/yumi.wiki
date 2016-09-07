# Setup YuMi Through the TouchPendant

Below list the steps of how to properly setup YuMi to interface with ROS using the TouchPendant. This wiki page will also show some useful functionality that is provided in the TouchPendant.

_Sections_

[Home Screen](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#home-screen "Home Screen")

[Setup YuMi for ROS Interface](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-for-ros-interface "Setup YuMi for ROS Interface")
* [Set All Tasks to Active](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#set-all-tasks-to-active "Set All Tasks to Active")
* [Set Program Pointer to Main Function for All Tasks](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#set-program-pointer-to-main-function-for-all-tasks "Set Program Pointer to Main Function for All Tasks")
* [Running the Tasks](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#running-the-tasks "Running the Tasks")
* [Stopping and Re-Running the Tasks](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#stopping-and-re-running-the-tasks "Stopping and Re-Running the Tasks")
* [Errors](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#errors "Errors")

[Other Basic Functionality](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#other-basic-functionality "Other Basic Functionality")
* [Enabling Lead Through Mode](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#enabling-lead-through-mode "Enabling Lead Through Mode")
* [Changing Gripper IP](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#changing-gripper-ip "Changing Gripper IP")
* [Moving the Gripper Using the TouchPendant](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#moving-the-gripper-using-the-touchpendant "Moving the Gripper Using the TouchPendant")

## Home Screen

Once the YuMi has been turned on, the TouchPendant screen should be similar to **Figure 1** below once the YuMi OS has been loaded. There are four buttons on this screen. 

1. The menu button is the button on the top left. 
2. On the right of menu button shows any message have been sent to the TouchPendant (messages are generally only sent from RAPID code and currently only show the user the current state of each RAPID task). 
3. The wide button on the top of the screen shows the event log, displaying any high-level operations that have been performed recently along with showing an errors that have popped up.
4. The button on the bottom right is the quick access button, which allows for easy access to some of the basic functionality. This includes turning the motors on and off, setting manual or automatic mode, changing the max motor speeds, and a few others.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Home_Screen.JPG" height="300px"/>
<p align="center">Figure 1. Home Screen.</p>

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

## Setup YuMi for ROS Interface

### Set All Tasks to Active

When the YuMi is first turned on, the state server tasks for each arm are started once the YuMi OS has been loaded on the TouchPendant. Before continuing below, all tasks need to be stopped (the only ones that should be running if the YuMi was just turned on is the state servers) and set to active. To do this, click the quick access button on the bottom right of the home screen. Once that button is pushed, a sidebar should appear on the right side of the screen as shown below in **Figure 2**.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Quick_Access_Bar.JPG" height="300px"/>
<p align="center">Figure 2. Quick Access Sidebar.</p>

Click the bottom button on in the quick access menu sidebar (a hollow circle branching to three smaller filled circles) to bring up the active tasks list. The screen should be the same as **Figure 3** below, with the tasks _T\_ROB\_L_ and _T\_ROB\_R_ checked, and the rest unchecked. 

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Active_Tasks_Before.JPG" height="300px"/>
<p align="center">Figure 3. Original Active Task List.</p>

If YuMi has just been turned on, then the state server tasks (at the bottom) should be running, and the rest should be stopped. Set all the tasks as active by checking all of the boxed on the left of the listed tasks. Then click the stop button on the bottom right of the TouchPendant (not the screen) to stop all of the tasks. The active task list on the screen should then look the same as **Figure 4** below.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Active_Tasks_After.JPG" height="300px"/>
<p align="center">Figure 4. Modified Active Task List.</p>

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

### Set Program Pointer to Main Function for All Tasks

From the home screen, click the menu button on the top left, then click _Program Editor_ (menu screen shown in **Figure 5**. The screen will show the list of tasks that are on YuMi, the list should look the same as shown in **Figure 6**.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Main_Menu.JPG" height="300px"/>
<p align="center">Figure 5. Main Menu List.</p>

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Program_Editor.JPG" height="300px"/>
<p align="center">Figure 6. Task List Window.</p>

Click on one of the tasks (**Figure 7** shows the screen if the T_ROB_L task is chosen), and the RAPID code should be displayed as shown in **Figure 7**. To set the program pointer to the main function, first click the _Debug_ button showed on the bottom menu bar. A sidebar should appear as shown in **Figure 8**. Click the button labeled _PP to Main_ to set the program point to main for the task displayed.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Task_Editor.JPG" height="300px"/>
<p align="center">Figure 7. RAPID Task Editor Window.</p>

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Debug_Sidebar.JPG" height="300px"/>
<p align="center">Figure 8. Debug Menu Sidebar.</p>

This process will need to be repeated for each of the tasks. Push the menu button on the top right, then press the _Program Editor_ button again. Click a different task than has been previously chosen, then reset the program pointer to main as described above. This needs to be done for all six tasks.

When setting the program pointer to the main function for the 4 server tasks (left and right motion server, left and right state server), an error will pop up similar to the one shown below in **Figure 9**. If this occurs, it is normal. This would need to be fixed in the RAPID code. When this error appears, click the _Acknowledge_ button on the bottom right of the screen to make it go away. If all the task windows are displayed, the user does not need to click the _Acknowledge_ button four time each time the tasks need to be reset. To only need to push the button once, after the first time a tasks program pointer is set to the main function and the screen appears, instead of pushing the _Acknowledge_ button, click a window of another task. Each of the server tasks program pointers can then be set to the main function without the error continually popping up. Once all the server tasks pointer pointers have been reset, then click the wide bar at the top of the screen to bring up the error again. Now the _Acknowledge_ button can be clicked to allow for the tasks to be executed.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Server_Restart_Error.JPG" height="300px"/>
<p align="center">Figure 9. Server Program Pointer Reset Error.</p>

There can be six different windows open at the same time. The windows are shown at the bottom of the screen as buttons that allow the user to easily switch to a previous window. After resetting the program pointer for each task, the RAPID editors for each task can be cycled through by clicking their respective window button at the bottom of the screen. If the user wishes to open another window when six windows are already displayed, then a message will pop-up letting the user to know that there can't be more than size screens displayed. To close out of a window, click its respective button at the bottom of the screen and click the close button on the top right of the screen (shown as an **X**).

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

### Running the Tasks

Once all of the operations listed above have been completed, then the tasks can be executed. To do this, press the play button located on the bottom right of the TouchPendant (not the screen). At the beginning of the script, the left and right motion tasks and motion servers (total of 4 tasks, 2 for each arm) will wait until the gripper have been calibrated before waiting to connect with an external computer.

The calibration includes the gripper moving towards the close position, then opening and closing the gripper to indicate that the grippers are now calibrated. Occasionally the grippers will not close completely before calibrating, thus setting the zero position incorrectly. If this occurs, stop the tasks, reset each tasks program pointers to the main function, then restart all of the tasks as described below. 

If one of the grippers does not move at all, then most likely the tasks program pointer was not set to the main function. Stop the tasks, set the tasks program pointers to the main function, then restart all of the tasks as described below. 

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

### Stopping and Re-Running the Tasks

To stop the tasks, simply click the stop button on the bottom right of the TouchPendant (not the screen). If the user would like to re-run the tasks, first set all of the tasks program pointer to the main functions, as described above, then click the play button on the bottom right of the TouchPendant (not the screen).

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

### Errors

During execution, if YuMi is about to reach a collision, detects contact with an external objects that is over a certain threshold, or some of the other integrated safety features are triggered, than an error screen will be displayed on the TouchPendant as shown below in **Figure 10**. When this happens, the task that triggered the error (most likely the T_ROB_L or T_ROB_R task) will be stopped, but the other tasks will continue to executed. Since all of the tasks are needed to properly communicate with an external computer that is running ROS, the tasks need to be stopped and restarted before trying to continue to interface with YuMi from an external computer. The steps to stop and restart all of the tasks is shown above in the **_Stopping and Re-Running the Tasks_** section.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Error_Supervision.JPG" height="300px"/>
<p align="center">Figure 10. Example Error Message.</p>

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

## Other Basic Functionality

### Enabling Lead Through Mode

YuMi has a built in lead through mode which initiated a gravity compensating controller on the specified arm. This allows for the arm to be manually moved without affecting any of the internal hardware. To get to this mode, click the menu button on the top left of the screen, then click _Jogging_. Then screen should look similar to **Figure 11** below. To enable to the lead through mode, click the button labeled _Enable Lead-through_ at the bottom right of the Jogging window. The gravity compensating controller will then be activated on the current mechanical unit, as displayed in the Jogging window.

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Jogging_Menu.JPG" height="300px"/>
<p align="center">Figure 11. Jogging Menu.</p>

Changing the active mechanical group can either be done by clicking the text on the right of the _Mechanical unit:_ property shown at the top of the Jogging window, or by clicking the button on the right side of the TouchPendant (not the screen) that shows a three link robot arm on the right of two white rectangles and a white upside down T-bar.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

### Changing Gripper IP

To move the gripper on the TouchPendant, click the menu button at the top right of the screen, then click _Smart Gripper_. This will bring you to a screen that should look the same as below in **Figure 12**. 

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Gripper_Menu.JPG" height="300px"/>
<p align="center">Figure 12. Smart Gripper Menu.</p>

The left most button labeled _Configuration_ will bring you to a screen as shown below in **Figure 13**. Each gripper has its own IP address that is set by sending it a command. If a gripper with the IP of a left gripper (192.168.125.40 for the left gripper, 192.168.125.30 for the right gripper) is placed on the right arm, then YuMi will recognize that gripper as still being a left gripper. 

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Gripper_Configuration.JPG" height="300px"/>
<p align="center">Figure 13. Smart Gripper Configuration Menu.</p>

To change the IP of the gripper, the _Right to left_ and _Left to right_ buttons can be used to override the IP. The best way to do this is to turn off the other gripper (if attached), which can be done by clicking its respective button the left side of the Configuration screen in the button group labeled _Power Switch_. Once the other gripper is completely off, then push whichever button is active to on the right side of the screen to change the IP of the gripper. This process can be repeated for the other hand if it is necessary to change its IP.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")

### Moving the Gripper Using the TouchPendant

To move the gripper on the TouchPendant, click the menu button at the top right of the screen, then click _Smart Gripper_. This will bring you to a screen that should look the same as in **Figure 12** above. 

To move one of the gripper, click its respective button on the current screen. The screen should then look the same as **Figure 14** below. To decrease the amount the gripper is open, click the _Job -_ button, and vice versa for the _Job +_ button. 

<p align="center">
  <img src="https://github.com/ethz-asl/yumi/blob/addition/Demo/misc/documentation/yumi_setup/Gripper_Manipulate_Menu.JPG" height="300px"/>
<p align="center">Figure 14. Gripper Manipulation Menu.</p>

To move to a specified location, enter the desired gripper position in millimeters on the right of the _Move to_ button, then click the _Move to_ button. Same goes for the _Grip to_ button, but the _Grip to_ button will hold the specified position with the force displayed on the bottom right of the screen on the right of the label _Force: (N)_. This force can also be adjusted by clicking on the edit box on the right of the text _Force: (N)_.

The button on the top of the left side of the screen in the button group labeled _Setup_ shows if the gripper is calibrated (red means not calibrated, green means calibrated). To calibrate the gripper, first jog the gripper to the closed position by using the _Jog -_ button, then click the calibrate button on the top-right of the window. The gripper is now calibrated. 

To go back to the previous screen to manipulate the other gripper, click the _Close_ button located on the bottom right of the window.

**NOTE:** The gripper can be at a maximum of 25mm for the open position, and a minimum of 0mm for the closed position.

If the program stopped and the last command sent to one of the grippers is to grip inward with a force, then go the the grippers respective menu as described above, and click the _Job +_ button to open the gripper.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi#setup-yumi-through-the-touchpendant "Back to Top")