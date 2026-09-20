| Top: [[Home]] |
| --------------------- |

Recall in the previous page we ran the simulation with the command:

```
ros2 launch all_seaing_lab sim.launch.py
```

Let's try to understand what's happening behind the scenes here. But first, we need to understand what a node is.

## Background

What is a ROS node? From the ROS 2 documentation itself:

>Each node in ROS should be responsible for a single, modular purpose, e.g. controlling the wheel motors or publishing the sensor data from a laser range-finder. Each node can send and receive data from other nodes via topics, services, actions, or parameters.
>
>A full robotic system is comprised of many nodes working in concert. In ROS 2, a single executable (C++ program, Python program, etc.) can contain one or more nodes.

Practically, a ROS node is a Python or C++ program that performs a specific task. 

## Tasks
### 1 Running the simulation node

Earlier, we started the simulation environment with `ros2 launch all_seaing_lab sim.launch.py`. In this lab, the simulation functionalities are encompassed in one ROS node: `sim_engine.py`. We can start this node individually with the command (don't forget to source the workspace!):

```
ros2 run all_seaing_lab sim_engine.py
```

### 2 Using the ROS 2 CLI tools

A singular node doesn't do much by itself. A complete robotics system usually involves multiple nodes all communicating with each other. To faciliate the communication between nodes, ROS 2 nodes primarily use [topics](https://docs.ros.org/en/humble/Concepts/Basic/About-Topics.html): a bus for nodes to exchange messages. Nodes can publish messages to a topic, and nodes that subscribe to that topic will then receive the message.

We can use ROS command line interface(CLI) tools to view information about topics. From your terminal, run

```
ros2 topic list
```
to see active topics. If you have the sim_engine node running, quit out of the node using CTRL-C and run `ros2 topic list` again.

You should notice the topics `/boat_pose, /cmd_vel, /world_map` disappeared when we ran ros2 topic list again.

This is because the sim_engine node was actively using those topics. Specifically, it was _subscribing_ to `/cmd_vel` and _publishing_ data to `/boat_pose` and `/world_map`. You can use ROS CLI tools to view more information about those topics. We list some common ones here:

* `ros2 topic echo <topic>`: Output messages from a topic
* `ros2 topic info <topic>`: Print information about a topic
* `ros2 topic hz <topic>`: Print the average topic receiving rate to screen

### 3 Making the boat move

We can also use `ros2 topic pub` to publish a message to a topic. Let's try manually moving boat by publishing to the target velocity topic (`\cmd_vel`).

Start the simulation node with:

```
ros2 run all_seaing_lab sim_engine.py
```

Run this command to publish to the target velocity topic:

```
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.3}}"
```

In NoVNC(http://localhost:6080/vnc.html?resize=remote), right click the background and select Rviz.

Select the Add button in the bottom left corner > By topic > Pose (under boat_pose) > OK

You should be seeing the boat (represented by a red arrow) spinning around in a circle, moving at our target velocity!


***

Reference pages: [ROS 2 CLI tools](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html#)
| Back: [Running the Simulation Environment](Running-the-Simulation) | Top: [[Home]] | Next: [[Waypoint Following]] |
| :----------------------------------------------------------------------- | :-------------------: | -----------------------------------: |

