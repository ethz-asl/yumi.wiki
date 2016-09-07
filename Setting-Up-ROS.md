# Setting up ROS for YuMi Interface

#### _Sections_

[Loading an Existing vs Simulated YuMi into ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-vs-simulated-yumi-into-ros "Loading an Existing vs Simulated YuMi into ROS")

[Before Connecting to YuMi from ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#before-connecting-to-yumi-from-ros "Before Connecting to YuMi from ROS")

[Starting YiMi State/Motion Servers and Motion Tasks in ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#starting-yumi-statemotion-servers-and-motion-tasks-in-ros "Starting YuMi State/Motion Servers and Motion Tasks in ROS")

[Loading YuMi into ROS](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-yumi-into-ros "Loading YuMi into ROS")

## Loading an Existing vs Simulated YuMi Into ROS

The difference between loading an existing YuMi into ROS compared to a simulated YuMi is that the joint states of the YuMi arms are updated by the existing YuMi using the state server, while the joint states of a simulated YuMi is not provided by an outside system. For this reason before loading YuMi into ROS, if it is being interfaced with a existing YuMi, the state and motion servers need to be executed and connected with the existing YuMi. The state server is used to receive input from the existing YuMi in regards to the current joint values for the arms which is then published to the _joint\_states_ topic. Then when YuMi is loaded into ROS, the position of YuMi is updated to the joint states being published to the _/joint_states_ topic.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")

## Before Connecting to YuMi from ROS

Before interfacing YuMi with ROS, ensure that YuMi has been setup properly as described in the [Setting Up YuMi wiki page](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi "Setting Up YuMi Wiki Page").

Once all tasks have been executed and are waiting for a connection, then the state and motions servers can be executed from ROS as described in the next section. The way to check if all tasks are waiting for a connection, the TouchPendant should have the text shown below four times (once for each server).

```bash
Waiting for connection.
```

#### _For Running the Lead Through Script_

If the [lead through script](https://github.com/ethz-asl/yumi/blob/master/yumi_scripts/src/lead_through.cpp "YuMi Lead Through Script") is planned to be run with an existing YuMi, then only the state server tasks should be set to active before clicking the play button. For information on how to set tasks to active/inactive, please refer to the [Setting Up YuMi wiki page](https://github.com/ethz-asl/yumi/wiki/Setting-Up-YuMi "Setting Up YuMi Wiki Page"). 

Once the state servers have been executed and are waiting for a connection, then the state servers can be executed from ROS as described in the next section. The way to check if the state servers are waiting for a connection, the TouchPendant should have the text shown below two times (once for each state server).

```bash
Waiting for connection.
```

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")

## Starting YuMi State/Motion Servers and Motion Tasks in ROS

To start the state and motion servers in ROS, execute the following command if using YuMi quick commands:

```bash
yumi_server two_grippers
```
> If you are not using two grippers, then replace **two_grippers** with the appropriate command. For more information on appropriate commands, please refer to the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

If you are not using YuMi quick commands, please find the equivalent command on the [YuMi quick commands page](https://github.com/ethz-asl/yumi/wiki/YuMi-Quick-Commands "YuMi Quick Commands Page").

Check the TouchPendant to ensure that a connection was made with all four servers (state and motion server for each arm). To check this, the text below should be displayed four times on the screen of the TouchPendant. If the text below is not displayed four times, then exit the yumi server node (ctrl + c) and execute the **yumi_server** command again. Repeat this process until the text below is displayed four times indicating all four servers have been connected with the servers in ROS.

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

YuMi should be displayed in RViz with the current position of the existing YuMi. If the YuMi arms are moved, then the arms of YuMi will also be moved in RViz to the respective new position.

[Back to top](https://github.com/ethz-asl/yumi/wiki/Loading-Existing-YuMi#loading-an-existing-yumi-into-ros "Back to Top")