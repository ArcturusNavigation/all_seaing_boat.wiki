| Top: [[Home]] |
| --------------------- |


## Follow the Path

Objective: Create an autonomous program that navigates a predefined path while staying inside the boundaries indicated by buoys.

### 1 Introduction

Now that you have learned the basics of ROS 2, Let's apply what we learned to solve a simplified version of a real Roboboat task named Follow the Path. The objective of Follow the Path is to traverse a predefined path marked by red and green buoys (you can learn more about this task [here](https://robonation.gitbook.io/roboboat-resources/section-3-autonomy-challenge/3.2-task-descriptions#id-3.2.2-task-2-mapping-migration-patterns-follow-the-path)). Unlike the Roboboat task, obstacles are not a concern here.

Let's start by launching the simulation with the course loaded, using the course launch argument:

```bash
ros2 launch all_seaing_lab sim.launch.py course:=course_1.yaml
```

The RViz panel that pops up should now include red and green buoys, marking the Follow the Path course. The buoys are published as two [markers](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/Marker.html) in the order of the course, one for the green buoys and one for the red buoys.

### 2 Completing the Task

Now its your turn! Create a new ROS 2 node that can navigate the course autonomously using the waypoint finder you coded up in the last tutorial. Remember to git add, commit, and push as you work! If you're not sure of how to start, here is an outline that can guide you through this lab:

<details>
  <summary>Outline</summary>
  <ul>
    <li>Create a node (say follow_path.py) that subscribes to the buoy topics red_buoys and green_buoys.</li>
    <li>Implement a helper function to determine the midpoint of the buoys</li>
    <li>Use the waypoint follower node to navigate to the midpoints</li>
    <li>Implement the transition logic from one midpoint to the next. This will likely involve setting some sort of acceptance range where the boat is considered to have "reached the waypoint" if it is in the range. </li>
  </ul>
</details>

After you have coded the new ROS 2 node, add the new task node to the simulation launch file and run the simulation. The completed task should look something like this:


https://github.com/user-attachments/assets/358b45c3-cfc6-487f-a946-8a7466dd981f


For reference, there is a completed version of this lab in the branch `/lab0_solution` of this github repository.

| Back: [[Waypoint Following]] | Top: [[Home]] | Next: [[Home]] |
| :----------------------------------------------------------------------- | :-------------------: | -----------------------------------: |
