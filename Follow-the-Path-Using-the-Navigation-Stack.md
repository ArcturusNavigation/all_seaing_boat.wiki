## Arcturus Localization, Mapping, and Navigation Stack
TODO: Add a thorough description and explanation of our stack and what they can use/how they can interface with it to complete tasks.

## Going through a pair of buoys using the navigation stack

Now that you know how to use the `ObstacleMap` message and deal with buoys' positions in 2D, let's use the Arcturus localization, mapping, and navigation stack to achieve better results. Notably:
1. You will subscribe to the `obstacle_map/global` topic, which is the same type as `obstacle_map/local` ([`ObstacleMap`](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/msg/ObstacleMap.msg)), but it now has the fields related to the buoys' position in the global frame populated as well. So, now, instead of using the local frame coordinates, you are using global ones.
2. In order to pick the buoys and navigate to them, you also need to know the robot's position. You can do that using the provided `self.get_robot_pose()` function of the base action server class (which your node inherits from), and it will give you an **(x,y,heading)** tuple with the robot's position and orientation in the global frame. 
3. Now that you have the robot's and detected buoys' positions, how are you going to pick the buoys you want to go through? You need to make some assumptions (***hint:** in front of the robot, closest to it, right green, left red*)
4. Using the picked buoys' positions, you can easily compute the waypoint position like you did in the last part (just x,y position, no need to compute the orientation here). Then, you have all the information you need to send to the A* planner node, so you just make a `follow_path` service request (of action type [`FollowPath`](https://github.com/ArcturusNavigation/all_seaing_vehicle/blob/main/all_seaing_interfaces/action/FollowPath.action)) using that information and setting the parameters appropriately. TODO: Add an example A* service request code to not have to debug that

For now, you don't have to worry about terminations conditions and transitions between buoys, that'll be the next (and last) part of the lab.


The end result should look like this:

TODO: add a video of the end result in RViz after coding the solution

### Editing and running the code
TODO

### Steps to success

* This time you don't have a control loop, like when you did the PID controller. The control loop is handled by the PID controller node, so you just send the waypoint once (or maybe more than once if the goal failed for some reason, then you do the same computation again and send a new waypoint).
* To check if a buoy is in front of the robot, there are two ways to do it. You now have both the local and global coordinates of the buoys detected, so you can use either of those, but one of them might be harder, so think about it before starting to code (you also have the robot's position **and orientation**). Think about the robot's coordinate frame, and keep in mind that, in that frame (not the global frame), **x is forwards**.

### Debugging tips:
* As before, use informative markers, and publish info messages with the action server's status and maybe some computation/selection steps.

## Transitioning between pairs
In the competition you don't have just a single pair of buoys, but instead need to go through a path with many pairs of green and red buoys. Therefore, although the idea is the same as in the previous sections, you need to detect when you've passed one pair of buoys and need to compute a new waypoint corresponding to the next pair (if it exists). You'll change the code you wrote in the previous section to handle that.

When you don't see any more buoy pairs in front, send a stop command. When that's the case for more than 5 seconds, send a goal success response to the task server.

The end result should look like this:

TODO: add a video of the end result in RViz after coding the solution

### Editing and running the code
TODO

### Steps to success
* You know which buoy is left and which buoy is right from when you compute them. Given that information, and assuming that you have a function that tells you, given three points in order, whether they form a clockwise or a counterclockwise angle, how can you compute whether the robot has passed the selected buoy pair? That function is given in the skeleton code of the last section.

### Debugging tips:
* Markers and info messages are your friends in case of uncertainty, don't be afraid to use them. Computation/selection steps and action server status is where most of the confusion happens.

If you are done, **congratulations on completing the Arcturus Autonomy Onboarding Lab!** You may talk to one of the leads (Panos or Brendon) about picking up a task and getting to actual work.