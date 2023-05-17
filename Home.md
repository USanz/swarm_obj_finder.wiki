# Introduction

<a href="https://github.com/USanz/swarm_obj_finder/blob/main/doc/data_flow_scheme.png">
<img src="https://github.com/USanz/swarm_obj_finder/blob/main/doc/data_flow_scheme.png"
     align="right"
     width="650"
     alt="Nodes communication scheme.">
</a>

This project consist of localizing an object using a communicated robot swarm using [ROS2 Foxy](https://docs.ros.org/en/foxy/index.html) and [Zenoh-flow](https://zenoh.io/blog/2023-02-10-zenoh-flow/).

All the nodes were tested using ROS2 Foxy Fitzroy distribution and two or more turtlebot3 waffle model in simulation using [Gazebo simulator](https://gazebosim.org/home).

I strongly recommend to check in my [previous application](https://github.com/USanz/follow_beacon) first, which consisted in QR code detection and following by a turtlebot 3 burger model robot, using ROS2 foxy and zenoh-flow as well. More technical information about zenoh and zenoh-flow can be found in [its wiki](https://github.com/USanz/follow_beacon/wiki) since it was my first testing field for this technology.

***

## What is Zenoh-flow?

[Zenoh-flow](https://zenoh.io/blog/2023-02-10-zenoh-flow/) is the union of Zenoh and data flow programming: a declarative framework for computations that span from the Cloud to the Thing.

***

# Installation and building

First of all you will need to install all the requirements and dependencies of this repository.
To achieve this, follow the instructions linked in the [Requirements part](https://github.com/USanz/swarm_obj_finder#requirements) of the [README.md](https://github.com/USanz/swarm_obj_finder#readme) file.

Then, you will have to clone this repository inside your src/ folder of your ROS2 workspace:

```
cd <your-ros2-workspace-path>/src
git clone https://github.com/USanz/swarm_obj_finder.git
```

And build the ROS2 package (for the ROS2 launcher that starts gazebo, rviz and nav2 and spawns the robots):

```
cd ..
colcon build --symlink-install
```

***

# Running it

1. Change the RMW implementation:

    In order to make the zenoh-bridge-dds work we should be using cycloneDDS as our RMW implementation, run:

    ```
    export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
    ```

2. Allow multicast in the loopback interface:

    To make nav2 work with this RMW implementation you should allow multicast in the loopback interface:

    ```
    sudo route add -net 224.0.0.0 netmask 240.0.0.0 dev lo
    ```

    > Note: you can instead run the script provided in this repository: [```set_loopback_multicast.sh```](https://github.com/USanz/swarm_obj_finder/blob/main/setup/set_loopback_multicast.sh).

> Note: if you don't want to be doing these two first steps every first time you run it, you can add the commands to your ```$HOME/.bashrc``` file.

3. Run the ros2 nodes, gazebo, rviz, and start nav2 in each robot:

    In order to run all the nodes, we will have to have the launcher, which is already modified to include the robot's namespaces, running in localhost, with the simulation time and the nav2 autostart parameters set to True:

    ```
    ROS_LOCALHOST_ONLY=1 ros2 launch swarm_obj_finder multi_tb3_simulation_launch.py autostart:=true use_sim_time:=true
    ```

    > Note: when running it multiple and consecutively times, some processes can freeze sometimes. In that case you can run: ```killall gazebo gzserver gzclient rviz2``` to kill all related processes and rerun it again.

4. When finished, you should specify each robot's starting pose using the Pose Estimate tool in each RViz window.

5. Run the Zenoh bridge in localhost and the Zenoh router:

    ```
    zenohd -c <your-workspace-path>/src/swarm_obj_finder/config/zenoh-router-cfg.json
    ROS_LOCALHOST_ONLY=1 <zenoh-bridge-dds-installation-folder>/zenoh-bridge-dds
    ```

    > Note: the bridge is in charge of translating DDS messages into Zenoh messages and the router makes the communication between the nodes possible.

6. Launch the data-flow also in localhost:

    ```
    ROS_LOCALHOST_ONLY=1 zf_uuid=$(zfctl launch <your-workspace-path>/src/swarm_obj_finder/data_flow.yaml)
    ```

    > Note: to kill it use: ```zfctl destroy $uuid```, where the ```$uuid``` environment variable is the combination of numbers and letters displayed by the previous launch command.


