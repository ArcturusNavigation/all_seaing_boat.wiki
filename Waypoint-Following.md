| Top: [[Home]] |
| --------------------- |

## Background

Now we want to move the boat around autonomously! The simplest form of autonomous boat movement is waypoint following, where we tell the boat a desired position (waypoint) and the boat will automatically move to the position. 
In a robust navigation system, we would want to create [an action server](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) that handles the entire long-running process of waypoint following (starting the ship, moving towards the goal, reaching the goal). 

For the purposes of this tutorial, we will instead create a waypoint following node that uses publishers and subscribers. The node will subscribe to the topics `goal_pose` and `boat_pose`, and publish the corresponding `cmd_vel` messages to drive the boat toward the goal.

## Tasks

### 1 Creating the publisher node 

The node we want to create has a couple of different functionalities, so we will implement the ability to drive the boat first. Specifically, we will have the waypoint following node publish a constant stream of cmd_vel messages that tells the boat to move forward.

To make editing files easier, open the `home/arcturus` folder in VS Code. From VS Code, in the `dev_ws/src/all_seaing_boat/all_seaing_lab/all_seaing_lab` directory, create a new file named `waypoint_follower.py`. In the file, copy and paste the following code:
```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

from geometry_msgs.msg import Twist, PoseStamped, Pose

class WaypointFollower(Node):
    def __init__(self):
        super().__init__('waypoint_follower')
        self.cmd_vel_publisher = self.create_publisher(Twist, '/cmd_vel', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        target_vel = Twist()
        target_vel.linear.x = 1.0
        self.cmd_vel_publisher.publish(target_vel)
        self.get_logger().info(f"Publishing: {target_vel}")


def main(args=None):
    rclpy.init(args=args)
    waypoint_follower = WaypointFollower()
    rclpy.spin(waypoint_follower)
    waypoint_follower.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```
Refer to the ROS tutorial page [here](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html#write-the-publisher-node) for a line-by-line breakdown of our publisher code. Before running this publisher node, we need to ensure package dependencies and entry points are correctly configured. In the directory above the current one (`dev_ws/src/all_seaing_boat/all_seaing_lab`), open `package.xml` and confirm the dependencies are listed in package.xml:
```
<exec_depend>rclpy</exec_depend>
<exec_depend>geometry_msgs</exec_depend>
```
These lines tell ROS 2 that the nodes in this package requires the libraries `rclpy` and `geometry_msgs`, which our publisher node imports from. 

In most ROS systems, CMake is used to handle builds. In the same directory, open `CMakeLists.txt`. In the `install(PROGRAMS` function, add the file name of the waypoint follower node executable:
```cmake
install(PROGRAMS
    ${PROJECT_NAME}/buoy_course.py
    ${PROJECT_NAME}/pid_controller.py
    ${PROJECT_NAME}/sim_engine.py
    ${PROJECT_NAME}/teleop_controller.py
    ${PROJECT_NAME}/waypoint_follower.py
    DESTINATION lib/${PROJECT_NAME}
)
```

Lastly, since the python files are executed via symbolic links, we need to ensure the source python files have the correct permissions to be ran as executables.

```bash
cd ~/arcturus/dev_ws
chmod +x src/all_seaing_boat/all_seaing_lab/all_seaing_lab/waypoint_follower.py
```

We're now ready to build the workspace and run the node. Inside the docker terminal, run the commands to build the workspace:
```
cd ~/arcturus/dev_ws
colcon build --symlink-install
```
In NoVNC, you can now run the publisher node with
```
cd ~/arcturus/dev_ws
source install/setup.bash
ros2 run all_seaing_lab waypoint_follower.py
```

### 2 Subscribing to topics

Currently, the waypoint following node only tells the boat to constantly go forward. We want the waypoint following node to also also account for the goal pose and the boat's current position in its autonomous navigation. To achieve this, the node will subscribe to the `boat_pose` and `goal_pose` topics and maintains internal states accordingly.

Below the line `self.cmd_vel_publisher = self.create_publisher(Twist, '/cmd_vel', 10)`, add these lines to subscribe to the boat and goal pose topics:

```python
self.goal_subscription = self.create_subscription(
    PoseStamped,
    'goal_pose',
    self.goal_callback,
    10
)
self.boat_subscription = self.create_subscription(
    PoseStamped,
    'boat_pose',
    self.boat_callback,
    10
)

self.goal_pose = Pose()
self.boat_pose = Pose()
```

We need to update the internal goal and boat poses with callback functions. Add these functions to the node:

```python
def boat_callback(self, msg):
    self.boat_pose = msg.pose

def goal_callback(self, msg):
    self.goal_pose = msg.pose
```

### 3 PID Waypoint Following
 
We have everything we need to implement the waypoint following logic! To convert the action of "follow the waypoint" into actual vehicle velocities, we will be using a [PID control system](https://www.ni.com/en/shop/labview/pid-theory-explained.html). The PID controller computes the difference between the goal and current positions, then outputs command velocities to steer the boat toward the goal. At the top of `waypoint_follower.py`, add these two lines to import the necessary libraries to implement our PID controller:

```python
from all_seaing_lab.pid_controller import PIDController, CircularPID
from tf_transformations import euler_from_quaternion
import math
```

A PID controller has three adjustable values(proportional, integral, and derivative) that define its behavior. These values determine how the control loop responds to errors, influencing how quickly it reacts, how much it corrects, and how smoothly it converges to the goal. ROS 2 provides us with parameters, a way to manage these values and adjust them at runtime.

Above the publisher and subscriber definitions, create the PID controller parameters and objects in `waypoint_follower.py`:

```python
Kpid_x = (
    self.declare_parameter("Kpid_x", [1.0, 0.0, 0.0])
    .get_parameter_value()
    .double_array_value
)
Kpid_y = (
    self.declare_parameter("Kpid_y", [1.0, 0.0, 0.0])
    .get_parameter_value()
    .double_array_value
)
Kpid_theta = (
    self.declare_parameter("Kpid_theta", [1.0, 0.0, 0.0])
    .get_parameter_value()
    .double_array_value
)
self.x_pid = PIDController(*Kpid_x)
self.y_pid = PIDController(*Kpid_y)
self.theta_pid = CircularPID(*Kpid_theta)
self.prev_update_time = self.get_clock().now()
```

When the node receives the goal pose, it should update the target setpoint in the PID controllers as well. Modify the member function goal_callback to be the following:

```python
def set_pid_setpoints(self, x, y, theta):
    self.x_pid.set_setpoint(x)
    self.y_pid.set_setpoint(y)
    self.theta_pid.set_setpoint(theta)

def reset_pid(self):
    self.prev_update_time = self.get_clock().now()
    self.x_pid.reset()
    self.y_pid.reset()
    self.theta_pid.reset()

def goal_callback(self, msg):
    self.goal_pose = msg.pose
    goal_pos = self.goal_pose.position
    self.reset_pid()
    self.set_pid_setpoints(
        goal_pos.x, 
        goal_pos.y, 
        math.atan2(goal_pos.y - self.boat_pose.position.y, goal_pos.x - self.boat_pose.position.x)
    )
```

We can now implement the PID control loop. Replace the `timer_callback` method with these methods:

```python
def update_pid(self, x, y, heading):
    dt = (self.get_clock().now() - self.prev_update_time).nanoseconds / 1e9
    self.theta_pid.set_setpoint(
        math.atan2(self.goal_pose.position.y - self.boat_pose.position.y, 
                   self.goal_pose.position.x - self.boat_pose.position.x))
    self.x_pid.update(x, dt)
    self.y_pid.update(y, dt)
    self.theta_pid.update(heading, dt)
    self.prev_update_time = self.get_clock().now()

def timer_callback(self):
    # Feed the new boat position to the PID controllers and calculate the new velocities
    nav_x = self.boat_pose.position.x
    nav_y = self.boat_pose.position.y
    heading = euler_from_quaternion([
        self.boat_pose.orientation.x,
        self.boat_pose.orientation.y,
        self.boat_pose.orientation.z,
        self.boat_pose.orientation.w,
    ])[2]
    self.update_pid(nav_x, nav_y, heading)
    x_output = self.x_pid.get_effort()
    y_output = self.y_pid.get_effort()
    theta_output = self.theta_pid.get_effort()
    x_vel = x_output * math.cos(heading) + y_output * math.sin(heading)
    y_vel = y_output * math.cos(heading) - x_output * math.sin(heading)

    target_vel = Twist()
    target_vel.linear.x = x_vel
    target_vel.linear.y = y_vel
    target_vel.angular.z = theta_output
    self.cmd_vel_publisher.publish(target_vel)
    self.get_logger().info(f"Publishing: {target_vel}")
```
Make sure to delete the `self.get_logger().info(f"Publishing: {target_vel}")` line in the `__init__` function.

After implementing the changes, your `waypoint_follower.py` should look something like this:
<details>
<summary>waypoint_follower.py</summary>

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

from geometry_msgs.msg import Twist, PoseStamped, Pose
from all_seaing_lab.pid_controller import PIDController, CircularPID
from tf_transformations import euler_from_quaternion
import math

class WaypointFollower(Node):
    def __init__(self):
        super().__init__('waypoint_follower')

        Kpid_x = (
            self.declare_parameter("Kpid_x", [1.0, 0.0, 0.0])
            .get_parameter_value()
            .double_array_value
        )
        Kpid_y = (
            self.declare_parameter("Kpid_y", [1.0, 0.0, 0.0])
            .get_parameter_value()
            .double_array_value
        )
        Kpid_theta = (
            self.declare_parameter("Kpid_theta", [1.0, 0.0, 0.0])
            .get_parameter_value()
            .double_array_value
        )
        self.x_pid = PIDController(*Kpid_x)
        self.y_pid = PIDController(*Kpid_y)
        self.theta_pid = CircularPID(*Kpid_theta)
        self.prev_update_time = self.get_clock().now()

        self.cmd_vel_publisher = self.create_publisher(Twist, '/cmd_vel', 10)
        self.goal_subscription = self.create_subscription(
            PoseStamped,
            'goal_pose',
            self.goal_callback,
            10
        )
        self.boat_subscription = self.create_subscription(
            PoseStamped,
            'boat_pose',
            self.boat_callback,
            10
        )

        self.goal_pose = Pose()
        self.boat_pose = Pose()
        
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def boat_callback(self, msg):
        self.boat_pose = msg.pose

    def set_pid_setpoints(self, x, y, theta):
        self.x_pid.set_setpoint(x)
        self.y_pid.set_setpoint(y)
        self.theta_pid.set_setpoint(theta)

    def reset_pid(self):
        self.prev_update_time = self.get_clock().now()
        self.x_pid.reset()
        self.y_pid.reset()
        self.theta_pid.reset()

    def goal_callback(self, msg):
        self.goal_pose = msg.pose
        goal_pos = self.goal_pose.position
        self.reset_pid()
        self.set_pid_setpoints(
            goal_pos.x, 
            goal_pos.y, 
            math.atan2(goal_pos.y - self.boat_pose.position.y, goal_pos.x - self.boat_pose.position.x)
        )

    def update_pid(self, x, y, heading):
        dt = (self.get_clock().now() - self.prev_update_time).nanoseconds / 1e9
        self.theta_pid.set_setpoint(
            math.atan2(self.goal_pose.position.y - self.boat_pose.position.y, 
                       self.goal_pose.position.x - self.boat_pose.position.x))
        self.x_pid.update(x, dt)
        self.y_pid.update(y, dt)
        self.theta_pid.update(heading, dt)
        self.prev_update_time = self.get_clock().now()

    def timer_callback(self):
        # Feed the new boat position to the PID controllers and calculate the new velocities
        nav_x = self.boat_pose.position.x
        nav_y = self.boat_pose.position.y
        heading = euler_from_quaternion([
            self.boat_pose.orientation.x,
            self.boat_pose.orientation.y,
            self.boat_pose.orientation.z,
            self.boat_pose.orientation.w,
        ])[2]
        self.update_pid(nav_x, nav_y, heading)
        x_output = self.x_pid.get_effort()
        y_output = self.y_pid.get_effort()
        theta_output = self.theta_pid.get_effort()
        x_vel = x_output * math.cos(heading) + y_output * math.sin(heading)
        y_vel = y_output * math.cos(heading) - x_output * math.sin(heading)

        target_vel = Twist()
        target_vel.linear.x = x_vel
        target_vel.linear.y = y_vel
        target_vel.angular.z = theta_output
        self.cmd_vel_publisher.publish(target_vel)
        self.get_logger().info(f"Publishing: {target_vel}")


def main(args=None):
    rclpy.init(args=args)
    waypoint_follower = WaypointFollower()
    rclpy.spin(waypoint_follower)
    waypoint_follower.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```
</details>

We now have a waypoint following node! To test out the waypoint following node: build the workspace, then head over to NoVNC and launch the simulation:

```bash
ros2 launch all_seaing_lab sim.launch.py
```

In another terminal, launch the waypoint following node:
```bash
ros2 run all_seaing_lab waypoint_follower.py
```

Pressing enter in the keyboard controller will enable autonomous mode and disable teleoperation commands. Use the "2D Goal Pose" button (located in the RViz ribbon) to set waypoints that your boat will follow!

As you can see in the simulation, the waypoint following behavior is inconsistent. This is because the PID controllers haven’t been tuned yet. You can adjust their parameters using this ROS 2 CLI command:

```bash
ros2 param set <node_name> <parameter_name> <value>
```

### 4 Adding waypoint following to launch file

We can make running the waypoint follower easier by adding it as a node that starts automatically when we launch the simulation. In the launch file (`sim.launch.py`), underneath the assignment of the teleop_controller_node variable, add the waypoint follower node:

```python
teleop_controller_node = Node(
    package="all_seaing_lab",
    executable="teleop_controller.py"
)

waypoint_follower_node = Node(
    package="all_seaing_lab",
    executable="waypoint_follower.py"
)
```

Underneath the node assignment code, in the `LaunchDescription`, add our new node (this tells ROS 2 to launch our waypoint follower node when we launch the simulation):

```python
[
    DeclareLaunchArgument(
        "launch_rviz", default_value="true", choices=["true", "false"]
    ),
    DeclareLaunchArgument(
        "course", default_value="none", description='file name of the course to be used in sim (.yaml)'
    ),
    rviz_node,
    sim_node, 
    teleop_controller_node,
    waypoint_follower_node,    <-- add this line of code
    keyboard_ld,
    buoy_course
]
```

Now, when we launch the simulation with 

```bash
ros2 launch all_seaing_lab sim.launch.py
```

the waypoint following node will automatically launch as well.

### 5 Committing your changes to Github

In a terminal, navigate to the all_seaing_boat directory.

```bash
cd <parent_directory>/all_seaing_boat
```

Run the command `git status` to view your current changes. You should see changes relating to waypoint_follower.py, package.xml, and CMakeLists.txt. We will now save these changes in git using the add-commit-push workflow:

```bash
git add -A
git commit -m "Added waypoint follower capabilities"
git push
```



***

Reference pages: [Writing a simple publisher and subscriber](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html), [Parameters](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html)

| Back: [[Moving the boat]] | Top: [[Home]] | Next: [[Navigating the Buoys]] |
| :----------------------------------------------------------------------- | :-------------------: | -----------------------------------: |





