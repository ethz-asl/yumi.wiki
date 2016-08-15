# Loading an Existing YuMi into ROS

The process of loading YuMi into ROS with a existing YuMi is currently prone to errors and requires more operations than should be required, but the process will be fixed as a future work. The current process is described below.

#### _Sections_

[Loading an Existing vs Simulated YuMi into ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-vs-simulated-yumi-into-ros "Loading an Existing vs Simulated YuMi into ROS")

[Starting YuMi State/Motion Servers and Motion Tasks](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#starting-yumi-statemotion-servers-and-motion-tasks "Starting YuMi State and Motion Servers and Motion Tasks")

[Starting YiMi State/Motion Servers and Motion Tasks in ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#starting-yumi-statemotion-servers-and-motion-tasks-in-ros "Starting YuMi State/Motion Servers and Motion Tasks in ROS")

[Loading YuMi into ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-yumi-into-ros "Loading YuMi into ROS")

## Loading an Existing vs Simulated YuMi Into ROS

The difference between loading an existing YuMi into ROS compared to a simulated YuMi is that the joint states of the YuMi arms are updated by the existing YuMi using the state server, while the joint states of a simulated YuMi is not provided by an outside system. For this reason before loading YuMi into ROS, if it is being interfaced with a existing YuMi, the state and motion servers need to be executed and connected with the existing YuMi. The state server is used to receive input from the existing YuMi in regards to the current joint values for the arms which is then published to the _joint\_states_ topic. Then when YuMi is loaded into ROS, the position of YuMi is updated to the joint states being published to the _/joint_states_ topic.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")

## Starting YuMi State/Motion Servers and Motion Tasks
> Please note that this section explains how to setup YuMi to run correctly for the MoveIt! integration script. For running the lead through script, please look at the **_For Running the Lead Through Script_** subsection below.

Before initiating the state and motions servers in ROS, these servers must be first initiated on YuMi. In order to do this, first ensure that all the necessary controller configurations and files have been placed on the YuMi controller as described in the [YuMi ROS integration wiki page](https://github.com/ethz-asl/yumi/wiki/YuMi-ROS-Integration "YuMi ROS Integration Wiki Page"). Then on the TouchPendant or through RobotStudio (if the computer running RobotStudio has been connected to YuMi) set the program pointer for the six tasks (state servers, motion servers, and motion tasks on each arm) to the main function (steps described below). Set all the tasks to active (steps described below), then the tasks can be executed using the play button on the TouchPendant or from RobotStudio.

The motion servers and tasks are synced upon initial execution while the state servers are not synced to any other tasks. This means that the motion servers and tasks wait until all of the motion servers and tasks have been started and wait for the grippers to calibrate before executing the rest of the main function. This is done to ensure there is not any data collision and other errors that could occur if the motion servers and tasks are not synced. 

Once all tasks have been executed and are waiting for a connection, then the state and motions servers can be executed from ROS as described in the next section. The way to check if all tasks are waiting for a connection, the TouchPendant should have the text shown below four times (once for each server).

```bash
Waiting for connection.
```

#### _For Running the Lead Through Script_

If the [lead through script](https://github.com/ethz-asl/yumi/blob/master/yumi_scripts/src/lead_through.cpp "YuMi Lead Through Script") is planned to be run with an existing YuMi, then only the state server tasks should be set to active before clicking the play button. For information on how to set tasks to active/inactive, please take a look at the **_Setting Tasks to be Active/Inactive_** subsection above. 

Once the state servers have been executed and are waiting for a connection, then the state servers can be executed from ROS as described in the next section. The way to check if the state servers are waiting for a connection, the TouchPendant should have the text shown below two times (once for each state server).

```bash
Waiting for connection.
```

#### _Setting Program Pointer to Main Function for All Talks_
> This can also be done through RobotStudio, but below only show instructions on resetting the program pointers on the TouchPendant.

To set the program pointer to the main function for all tasks on the TouchPendant, first click the drop down menu on the top left of the screen then click _Program Editor_. Ensure that all tasks have been stopped by clicking the quick access menu button on the bottom right of the screen, clicking the bottom button (icon consists of three smaller solid circles connected above a larger hollow circle), clicking the check boxes for all the tasks on the left of the _Tasks to Stop and Start_, then clicking the stop button on the TouchPendant. Once this is done, close out of the quick access menu by clicking the quick access menu button on the bottom right of the screen. 

Then you will need to go through each of the six tasks displayed on the screen in front of you (only the two state server tasks if you are planning on using the lead through script) and set their program pointers to the main functions. This is done by double clicking a task, clicking the _Debug_ button on the bottom middle of the screen, and clicking _PP to Main_. Click the _Tasks and Programs_ button on the top right of the screen to go back to the list of tasks in order to set the program pointers for the rest of the tasks to their main function.

After clicking _PP to Main_ for the server tasks, an error is commonly displayed stating that the _Background task stop_. Click acknowledge, and continue setting the remaining the remaining tasks program pointer to their main function.

#### _Setting Tasks to be Active/Inactive_

To change the set of tasks that should be active or inactive, click the quick access menu button on the bottom right of the screen, and click the bottom button (icon consists of three smaller solid circles connected above a larger hollow circle). A small panel will be displayed called _Tasks to Stop and Start_ with a list of tasks and their status. To set a task to be initiate when the play button is pushed (bottom right set of buttons on the TouchPendant), ensure that the check box next to the task is checked. To set a task to not initiate when the play button is pushed, ensure that the check box next to the task is not checked.

To close out of the quick access menu, click the quick access menu button on the bottom right of the screen.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")

## Starting YuMi State/Motion Servers and Motion Tasks in ROS

To start the state and motion servers in ROS, execute the following command if using YuMi quick commands:

```bash
yumi_server two_grippers
```
> If you are not using two grippers, then replace **two_grippers** with the appropriate command. For more information on appropriate commands, please refer to the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

If you are not using YuMi quick commands, please find the equivalent command on the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

Check the TouchPendant to ensure that a connection was made with all four servers (state and motion server for each arm). To check this, the text below should be displayed four times on the screen of the TouchPendant. If the text below is not displayed four times, then exit the yumi server node (ctrl + c) and execute the **yumi_server** command again shown above. Repeat this process until the text below is displayed four times indicating all four servers have been connected with the servers in ROS.

```bash
Client at 192.168.125.20
```
> The IP address shown above will be different depending on the IP address of the computer that is connecting with YuMi.

#### _For Running the Lead Through Script_

To start only the state servers in ROS, execute the following command if using YuMi quick commands:

```bash
yumi_server two_grippers state_servers_only
```
> If you are not using two grippers, then replace **two_grippers** with the appropriate command. For more information on appropriate commands, please refer to the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

If you are not using YuMi quick commands, please find the equivalent command on the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

Check the TouchPendant to ensure that a connection was made with the two state servers. To check this, the text below should be displayed twice on the screen of the TouchPendant. If the text below is not displayed twice, then exit the yumi server node (ctrl + c) and execute the **yumi_server** command again shown above. Repeat this process until the text below is displayed twice indicating all four servers have been connected with the servers in ROS.

```bash
Client at 192.168.125.20
```
> The IP address shown above will be different depending on the IP address of the computer that is connecting with YuMi.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")

## Loading YuMi into ROS

Once all of the above operations have been performed successfully, then the following command can be executed to load YuMi into ROS while displaying YuMi in RViz:

```bash
yumi rviz two_grippers
```
> If you are not using two grippers, then replace **two_grippers** with the appropriate command. For more information on appropriate commands, please refer to the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

If you are not using YuMi quick commands, please find the equivalent command on the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

YuMi should not be displayed in RViz with the current position of the existing YuMi. If the YuMi arms are moved, then the arms of YuMi will also be moved in RViz to the respective new position.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")